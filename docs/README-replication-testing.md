# Ceph CSI Replication Testing Architecture

This document provides a comprehensive analysis of how Ceph CSI implements and tests volume replication functionality, based on code analysis and architectural investigation.

## Table of Contents

- [Overview](#overview)
- [API Architecture](#api-architecture)
- [Replication Implementation](#replication-implementation)
- [Test Structure](#test-structure)
- [Required Setup](#required-setup)
- [Storage Capabilities Detection](#storage-capabilities-detection)
- [Example Configurations](#example-configurations)

## Overview

Ceph CSI implements volume replication using the **CSI-Addons specification**, providing disaster recovery capabilities through RBD mirroring. The implementation supports both journal-based and snapshot-based replication modes for asynchronous data protection across multiple Ceph clusters.

## API Architecture

### Communication Method

**Ceph CSI uses gRPC-based CSI-Addons for replication operations, NOT direct Kubernetes API calls or CRD operators for core functionality:**

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Kubernetes CRDs │ -> │ CSI-Addons       │ -> │ Ceph CSI Driver │ -> │ Ceph RBD        │
│ (User Interface)│    │ Operator         │    │ (gRPC Services) │    │ Mirroring APIs  │
│                 │    │ (Orchestration)  │    │                 │    │ (Storage)       │
└─────────────────┘    └──────────────────┘    └─────────────────┘    └─────────────────┘
```

### Key Components

1. **Kubernetes Layer**: 
   - `VolumeReplication` and `VolumeReplicationClass` CRDs for user interface
   - StorageClass provides configuration parameters

2. **CSI-Addons Operator**: 
   - Translates CRD changes into gRPC calls
   - Manages lifecycle of replication operations

3. **Ceph CSI Driver**: 
   - Implements gRPC replication services
   - Exposes CSI-Addons endpoint: `unix:///tmp/csi-addons.sock`
   - Located in: [`internal/csi-addons/rbd/replication.go`](internal/csi-addons/rbd/replication.go)

4. **Storage Backend**: 
   - Direct calls to Ceph RBD mirroring APIs
   - Supports journal-based and snapshot-based replication

## Replication Implementation

### Core gRPC Services

The `ReplicationServer` implements these key operations:

```go
// Core replication operations
type ReplicationServer struct {
    *replication.UnimplementedControllerServer
    *corerbd.ControllerServer
    driverInstance string
}
```

**Supported Operations:**
- `EnableVolumeReplication` - Enable mirroring on a volume
- `DisableVolumeReplication` - Disable mirroring
- `PromoteVolume` - Promote secondary to primary
- `DemoteVolume` - Demote primary to secondary
- `ResyncVolume` - Resync after split-brain scenarios
- `GetVolumeReplicationInfo` - Get replication status and health

### Replication Modes

1. **Snapshot-based**: Periodically scheduled mirror-snapshots
   ```yaml
   parameters:
     mirroringMode: snapshot
     schedulingInterval: "12m"
     schedulingStartTime: "16:18:43"
   ```

2. **Journal-based**: Write-ahead logging with journal replay
   ```yaml
   parameters:
     mirroringMode: journal
   ```

## Test Structure

### Test Files Location

Primary test file: [`internal/csi-addons/rbd/replication_test.go`](internal/csi-addons/rbd/replication_test.go)

### Test Categories

#### 1. Scheduling Validation Tests
```go
// Tests scheduling parameter validation
func TestValidateSchedulingInterval(t *testing.T)
func TestValidateSchedulingDetails(t *testing.T) 
func TestGetSchedulingDetails(t *testing.T)
```

**Coverage:**
- Interval format validation (`1h`, `30m`, `2d`)
- ISO 8601 start time format validation
- Parameter combination validation

#### 2. Replication Status Tests
```go
// Tests various replication states and health
func Test_getCurrentReplicationStatus(t *testing.T)
func TestCheckVolumeResyncStatus(t *testing.T)
func TestCheckRemoteSiteStatus(t *testing.T)
```

**Test Scenarios:**
- Primary/Secondary state detection
- Healthy/Error state handling  
- Split-brain detection and resolution
- Network connectivity issues
- Resync requirement detection

#### 3. Error Handling Tests
```go
// Tests proper gRPC error mapping
func TestGetGRPCError(t *testing.T)
```

**Error Code Mapping:**
- `ErrInvalidArgument` -> `codes.InvalidArgument`
- `ErrImageNotFound` -> `codes.NotFound`
- `ErrAborted` -> `codes.Aborted`
- `ErrFailedPrecondition` -> `codes.FailedPrecondition`
- `ErrUnavailable` -> `codes.Unavailable`

#### 4. Parameter Processing Tests
```go
// Tests parameter extraction and validation
func Test_getFlattenMode(t *testing.T)
func Test_timestampFromString(t *testing.T)
```

### Example Test Case

```go
{
    name: "test when mirroring is up and local is primary",
    args: corerbd.GlobalMirrorStatus{
        GlobalMirrorImageStatus: librbd.GlobalMirrorImageStatus{
            SiteStatuses: []librbd.SiteMirrorImageStatus{
                {
                    MirrorUUID:  "",
                    State:       librbd.MirrorImageStatusStateStopped,
                    Description: "local image is primary",
                    Up:          true,
                },
                {
                    MirrorUUID: "remote",
                    State:      librbd.MirrorImageStatusStateReplaying,
                    Description: `replaying, {"bytes_per_second":0.0,...}`,
                    Up:          true,
                },
            },
        },
    },
    status:    replication.GetVolumeReplicationInfoResponse_HEALTHY,
    statusMsg: "local image is primary",
}
```

## Required Setup

### 1. Infrastructure Requirements

**Multi-Cluster Ceph Setup:**
- Minimum 2 Ceph clusters with RBD mirroring configured
- Network connectivity between clusters for replication traffic
- Proper authentication setup between clusters
- RBD pools configured for mirroring

**Kubernetes Environment:**
- 2 Kubernetes clusters (primary and secondary)
- Network connectivity between clusters
- Identical storage classes on both clusters

### 2. Software Components

```bash
# Deploy CSI-Addons controller
kubectl create -f https://raw.githubusercontent.com/csi-addons/kubernetes-csi-addons/v0.10.0/deploy/controller/setup-controller.yaml

# Deploy CSI-Addons CRDs
kubectl create -f https://raw.githubusercontent.com/csi-addons/kubernetes-csi-addons/v0.10.0/deploy/controller/crds.yaml

# Deploy RBAC rules  
kubectl create -f https://raw.githubusercontent.com/csi-addons/kubernetes-csi-addons/v0.10.0/deploy/controller/rbac.yaml
```

**Required CRDs:**
- `volumereplicationclasses.replication.storage.openshift.io`
- `volumereplications.replication.storage.openshift.io`

### 3. CSI Driver Configuration

**Enable CSI-Addons endpoint in driver deployment:**
```yaml
args:
  - "--csi-addons-endpoint=unix:///tmp/csi-addons.sock"
  # other arguments...
```

**Configure volumes and mounts:**
```yaml
volumeMounts:
  - name: csi-addons-socket-dir
    mountPath: /tmp
volumes:
  - name: csi-addons-socket-dir
    emptyDir: {}
```

### 4. Testing Environment Setup

**Prerequisites for running tests:**
1. Go 1.19+ development environment
2. Access to Ceph cluster with mirroring enabled
3. Proper RBAC permissions for testing
4. Mock libraries for unit tests (already included)

**Run tests:**
```bash
# Run all replication tests
go test -v ./internal/csi-addons/rbd/

# Run specific test
go test -v ./internal/csi-addons/rbd/ -run TestValidateSchedulingDetails

# Run with coverage
go test -coverprofile=coverage.out ./internal/csi-addons/rbd/
```

## Storage Capabilities Detection

### How Capabilities are Detected

**Storage capabilities are detected through CSI gRPC calls, NOT through Kubernetes StorageClass objects.**

### 1. Plugin Capabilities Detection

From [`internal/rbd/identityserver.go`](internal/rbd/identityserver.go):

```go
func (is *IdentityServer) GetPluginCapabilities(
    ctx context.Context,
    req *csi.GetPluginCapabilitiesRequest,
) (*csi.GetPluginCapabilitiesResponse, error) {
    caps := []*csi.PluginCapability{
        // CONTROLLER_SERVICE capability
        // VOLUME_EXPANSION capability  
        // VOLUME_ACCESSIBILITY_CONSTRAINTS capability
        // GROUP_CONTROLLER_SERVICE capability (if supported)
        // SNAPSHOT_METADATA_SERVICE capability (if supported)
    }
    // Dynamic detection based on backend capabilities
    return &csi.GetPluginCapabilitiesResponse{Capabilities: caps}, nil
}
```

### 2. Controller Capabilities Detection

**Available through `ControllerGetCapabilities` RPC:**
- `CREATE_DELETE_VOLUME`
- `PUBLISH_UNPUBLISH_VOLUME` 
- `LIST_VOLUMES`
- `GET_CAPACITY`
- `CREATE_DELETE_SNAPSHOT`
- `LIST_SNAPSHOTS`
- `CLONE_VOLUME`
- `EXPAND_VOLUME`
- `VOLUME_CONDITION`
- `GET_VOLUME`
- `SINGLE_NODE_MULTI_WRITER`

### 3. Dynamic Feature Detection

**Runtime capability probing:**
```go
// Check if backend supports volume group snapshots
vgsSupported, err := features.SupportsGroupSnapGetInfo()
if err == nil && vgsSupported {
    // Add GROUP_CONTROLLER_SERVICE capability
}

// Check if backend supports snapshot differential  
rbdSnapDiffSupported, err := features.SupportsRBDSnapDiffByID()
if err == nil && rbdSnapDiffSupported {
    // Add SNAPSHOT_METADATA_SERVICE capability
}
```

### 4. StorageClass Role

**StorageClass provides configuration, not capability detection:**

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-rbd-sc
provisioner: rbd.csi.ceph.com  # Driver selection
parameters:
  # Configuration parameters - NOT capabilities
  clusterID: myid
  pool: mypool
  imageFormat: "2"
  imageFeatures: layering
  csi.storage.k8s.io/provisioner-secret-name: csi-rbd-secret
  csi.storage.k8s.io/node-stage-secret-name: csi-rbd-secret
```

### 5. Capability Detection Flow

```
1. CSI Registration    -> Driver registers with kubelet/controller
2. Capability Query    -> Kubernetes queries driver via GetPluginCapabilities gRPC
3. Feature Detection   -> Driver probes Ceph backend for supported features  
4. Dynamic Registration-> Capabilities registered based on backend support
5. Runtime Validation  -> Operations validate capabilities before execution
```

## Example Configurations

### VolumeReplicationClass

```yaml
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplicationClass
metadata:
  name: rbd-volumereplicationclass
spec:
  provisioner: rbd.csi.ceph.com
  parameters:
    mirroringMode: snapshot
    schedulingInterval: "12m" 
    schedulingStartTime: "16:18:43"
    replication.storage.openshift.io/replication-secret-name: csi-rbd-secret
    replication.storage.openshift.io/replication-secret-namespace: default
```

### VolumeReplication

```yaml
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplication
metadata:
  name: pvc-volumereplication
  namespace: default  # Same namespace as PVC
spec:
  volumeReplicationClass: rbd-volumereplicationclass
  replicationState: primary  # primary, secondary, or resync
  dataSource:
    apiGroup: ""
    kind: PersistentVolumeClaim
    name: rbd-pvc
```

### Disaster Recovery Workflow

**Primary Cluster Setup:**
1. Create PVC with RBD StorageClass
2. Deploy VolumeReplicationClass
3. Create VolumeReplication with `replicationState: primary`
4. Verify replication status

**Secondary Cluster Setup:**
1. Deploy matching StorageClass
2. Deploy VolumeReplicationClass (without scheduling)
3. Restore PVC/PV from backup (remove `claimRef`)
4. Create VolumeReplication with `replicationState: secondary`

**Failover Process:**
1. Scale down applications on primary
2. Update VolumeReplication to `replicationState: secondary` on primary
3. Update VolumeReplication to `replicationState: primary` on secondary
4. Scale up applications on secondary

## Conclusion

Ceph CSI replication is a sophisticated implementation that:

1. **Uses gRPC-based CSI-Addons** for core replication operations
2. **Leverages Kubernetes CRDs** for user interface and orchestration
3. **Implements comprehensive testing** covering various failure scenarios
4. **Detects capabilities dynamically** through CSI gRPC calls, not StorageClass
5. **Supports both journal and snapshot-based** replication modes
6. **Provides robust error handling** with proper gRPC status codes
7. **Enables disaster recovery workflows** with automated failover/failback

The testing framework covers scheduling validation, replication status handling, error scenarios, and parameter processing, ensuring reliable operation in production environments.