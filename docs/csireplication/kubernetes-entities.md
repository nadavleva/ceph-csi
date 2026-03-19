# Kubernetes Entities for CSI-Addons Replication

This document describes the Kubernetes entities and Custom Resource Definitions (CRDs) used by CSI-Addons for volume replication functionality in Ceph CSI.

## Table of Contents

- [Overview](#overview)
- [Standard Kubernetes Entities](#standard-kubernetes-entities)
- [CSI-Addons Custom Resource Definitions](#csi-addons-custom-resource-definitions)
- [Entity Relationships](#entity-relationships)
- [Configuration Examples](#configuration-examples)
- [Entity Lifecycle](#entity-lifecycle)
- [Troubleshooting](#troubleshooting)

## Overview

CSI-Addons replication functionality uses a combination of **standard Kubernetes storage objects** and **custom resources** to provide disaster recovery capabilities. The architecture separates configuration from operational concerns:

```
Standard K8s Resources          CSI-Addons CRDs
┌─────────────────────┐        ┌─────────────────────────┐
│ StorageClass        │        │ VolumeReplicationClass  │
│ PersistentVolume    │   ←→   │ VolumeReplication       │
│ PersistentVolumeClaim│       │                         │
└─────────────────────┘        └─────────────────────────┘
```

## Standard Kubernetes Entities

### 1. StorageClass

**Purpose:** Defines storage provisioning parameters and CSI driver selection.

**Key Fields for Replication:**
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-rbd-sc
provisioner: rbd.csi.ceph.com  # CSI driver identifier
parameters:
  # Basic RBD parameters
  clusterID: myid
  pool: mypool
  imageFormat: "2"
  imageFeatures: layering
  
  # Authentication
  csi.storage.k8s.io/provisioner-secret-name: csi-rbd-secret
  csi.storage.k8s.io/provisioner-secret-namespace: default
  csi.storage.k8s.io/controller-expand-secret-name: csi-rbd-secret
  csi.storage.k8s.io/controller-expand-secret-namespace: default
  csi.storage.k8s.io/node-stage-secret-name: csi-rbd-secret
  csi.storage.k8s.io/node-stage-secret-namespace: default
  
  # Volume binding (important for multi-cluster)
volumeBindingMode: Immediate  # or WaitForFirstConsumer
reclaimPolicy: Retain         # Required for disaster recovery
allowVolumeExpansion: true
```

**Replication Considerations:**
- **`reclaimPolicy: Retain`** is critical for disaster recovery
- **Identical StorageClass** should exist on both primary and secondary clusters
- **Parameters must match** between clusters for successful failover

### 2. PersistentVolume (PV)

**Purpose:** Represents actual storage volumes in the cluster.

**Critical Fields for Replication:**
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pvc-12345678-1234-1234-1234-123456789abc
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain  # Prevents deletion during DR
  storageClassName: csi-rbd-sc
  
  # CSI-specific fields
  csi:
    driver: rbd.csi.ceph.com
    volumeHandle: "0001-0024-cluster1-0000000000000001-pool-image-12345"
    volumeAttributes:
      clusterID: cluster1
      pool: mypool
      imageName: csi-vol-12345
      
  # Binding information (removed during DR restore)
  claimRef:
    apiVersion: v1
    kind: PersistentVolumeClaim
    name: my-pvc
    namespace: default
    uid: 12345678-1234-1234-1234-123456789abc
```

**Disaster Recovery Notes:**
- **Remove `claimRef`** when restoring PV to secondary cluster
- **`volumeHandle`** contains cluster-specific information
- **Retain policy** prevents automatic deletion

### 3. PersistentVolumeClaim (PVC)

**Purpose:** Request for storage by applications.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: csi-rbd-sc
  resources:
    requests:
      storage: 10Gi
status:
  phase: Bound
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
```

**Replication Impact:**
- **Namespace-scoped** - must be recreated in same namespace on secondary cluster
- **Binding** occurs automatically when PV is available
- **Size and access modes** must match between clusters

## CSI-Addons Custom Resource Definitions

### 1. VolumeReplicationClass

**Purpose:** Cluster-scoped resource containing driver-specific replication configuration.

**Full Specification:**
```yaml
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplicationClass
metadata:
  name: rbd-volumereplicationclass
spec:
  # CSI driver identifier - must match StorageClass provisioner
  provisioner: rbd.csi.ceph.com
  
  # Replication parameters
  parameters:
    # Replication mode: "snapshot" or "journal"
    mirroringMode: snapshot
    
    # Scheduling for snapshot-based replication
    schedulingInterval: "12m"      # Format: <num><m|h|d>
    schedulingStartTime: "16:18:43"  # ISO 8601 format (optional)
    
    # Flatten mode for parent images
    flattenMode: "never"  # "never" or "force"
    
    # Secret references for authentication
    replication.storage.openshift.io/replication-secret-name: csi-rbd-secret
    replication.storage.openshift.io/replication-secret-namespace: default
```

**Parameter Details:**

| Parameter | Description | Values | Required |
|-----------|-------------|---------|----------|
| `mirroringMode` | Replication method | `snapshot`, `journal` | Yes |
| `schedulingInterval` | Snapshot frequency | `1m`, `5h`, `2d` | Yes (snapshot mode) |
| `schedulingStartTime` | Schedule start time | ISO 8601 format | No |
| `flattenMode` | Handle parent images | `never`, `force` | No |
| `replication-secret-name` | Secret for auth | Secret name | Yes |
| `replication-secret-namespace` | Secret namespace | Namespace name | Yes |

### 2. VolumeReplication

**Purpose:** Namespace-scoped resource that links PVC to replication configuration.

**Full Specification:**
```yaml
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplication
metadata:
  name: pvc-volumereplication
  namespace: default  # Same as target PVC
  
spec:
  # Reference to VolumeReplicationClass
  volumeReplicationClass: rbd-volumereplicationclass
  
  # Replication state: primary, secondary, or resync
  replicationState: primary
  
  # Target PVC reference
  dataSource:
    apiGroup: ""
    kind: PersistentVolumeClaim
    name: my-pvc
    
status:
  # Operational status
  conditions:
    - type: Completed
      status: "True"
      reason: Promoted
      message: ""
      lastTransitionTime: "2021-05-04T07:39:00Z"
      
    - type: Degraded
      status: "False"
      reason: Healthy
      message: ""
      lastTransitionTime: "2021-05-04T07:39:00Z"
      
    - type: Resyncing
      status: "False"
      reason: NotResyncing
      message: ""
      lastTransitionTime: "2021-05-04T07:39:00Z"
  
  # State information
  state: Primary
  message: "volume is marked primary"
  observedGeneration: 1
  lastCompletionTime: "2021-05-04T07:39:00Z"
  lastStartTime: "2021-05-04T07:38:59Z"
```

**ReplicationState Values:**

| State | Description | Usage |
|-------|-------------|--------|
| `primary` | Volume is primary (active) | Normal operation, source for replication |
| `secondary` | Volume is secondary (standby) | Disaster recovery target |
| `resync` | Volume needs resynchronization | After split-brain or connection loss |

**Status Conditions:**

| Type | Status | Meaning |
|------|--------|---------|
| `Completed` | `True` | Replication operation successful |
| `Degraded` | `True` | Replication is unhealthy |
| `Resyncing` | `True` | Volume is being resynced |

## Entity Relationships

### Relationship Diagram

```
┌─────────────────────┐
│   StorageClass      │ ←─────┐
│   (csi-rbd-sc)      │       │
└─────────────────────┘       │
           │                  │
           ▼                  │
┌─────────────────────┐       │
│        PVC          │       │
│     (my-pvc)        │       │
└─────────────────────┘       │
           │                  │
           ▼                  │
┌─────────────────────┐       │
│        PV           │       │
│   (pvc-12345...)    │       │
└─────────────────────┘       │
           │                  │
           │                  │
┌─────────────────────┐       │
│ VolumeReplication   │ ──────┘
│ (pvc-volumerep)     │
└─────────────────────┘
           │
           ▼
┌─────────────────────┐
│VolumeReplicationClass│
│(rbd-volumerepclass) │
└─────────────────────┘
```

### Entity Dependencies

**Creation Order (Primary Cluster):**
1. **Secret** (authentication)
2. **StorageClass** (defines provisioning)
3. **VolumeReplicationClass** (defines replication config)
4. **PVC** (requests storage)
5. **PV** (created automatically by CSI driver)
6. **VolumeReplication** (enables replication)

**Disaster Recovery Order (Secondary Cluster):**
1. **Secret** (must exist first)
2. **StorageClass** (identical to primary)
3. **VolumeReplicationClass** (replication config)
4. **PV** (restored from backup, `claimRef` removed)
5. **PVC** (restored from backup)
6. **VolumeReplication** (with `replicationState: secondary`)

## Configuration Examples

### Complete Multi-Cluster Setup

#### Primary Cluster Configuration

```yaml
# 1. Secret for Ceph authentication
apiVersion: v1
kind: Secret
metadata:
  name: csi-rbd-secret
  namespace: default
type: Opaque
data:
  userID: YWRtaW4=      # base64: admin
  userKey: <ceph-key>    # base64 encoded Ceph key

---
# 2. StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-rbd-sc
provisioner: rbd.csi.ceph.com
parameters:
  clusterID: cluster1
  pool: rbdpool
  imageFormat: "2"
  imageFeatures: layering
  csi.storage.k8s.io/provisioner-secret-name: csi-rbd-secret
  csi.storage.k8s.io/provisioner-secret-namespace: default
  csi.storage.k8s.io/controller-expand-secret-name: csi-rbd-secret
  csi.storage.k8s.io/controller-expand-secret-namespace: default
  csi.storage.k8s.io/node-stage-secret-name: csi-rbd-secret
  csi.storage.k8s.io/node-stage-secret-namespace: default
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: Immediate

---
# 3. VolumeReplicationClass
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplicationClass
metadata:
  name: rbd-volumereplicationclass
spec:
  provisioner: rbd.csi.ceph.com
  parameters:
    mirroringMode: snapshot
    schedulingInterval: "5m"
    schedulingStartTime: "09:00:00-05:00"
    replication.storage.openshift.io/replication-secret-name: csi-rbd-secret
    replication.storage.openshift.io/replication-secret-namespace: default

---
# 4. PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: csi-rbd-sc
  resources:
    requests:
      storage: 100Gi

---
# 5. VolumeReplication (after PVC is bound)
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplication
metadata:
  name: database-pvc-replication
  namespace: production
spec:
  volumeReplicationClass: rbd-volumereplicationclass
  replicationState: primary
  dataSource:
    apiGroup: ""
    kind: PersistentVolumeClaim
    name: database-pvc
```

#### Secondary Cluster Configuration

```yaml
# 1. Same Secret (with secondary cluster credentials)
apiVersion: v1
kind: Secret
metadata:
  name: csi-rbd-secret
  namespace: default
type: Opaque
data:
  userID: YWRtaW4=      # base64: admin
  userKey: <ceph-key-2>  # base64 encoded Ceph key for cluster 2

---
# 2. Same StorageClass (cluster2 parameters)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: csi-rbd-sc
provisioner: rbd.csi.ceph.com
parameters:
  clusterID: cluster2  # Different cluster ID
  pool: rbdpool
  imageFormat: "2"
  imageFeatures: layering
  csi.storage.k8s.io/provisioner-secret-name: csi-rbd-secret
  csi.storage.k8s.io/provisioner-secret-namespace: default
  csi.storage.k8s.io/controller-expand-secret-name: csi-rbd-secret
  csi.storage.k8s.io/controller-expand-secret-namespace: default
  csi.storage.k8s.io/node-stage-secret-name: csi-rbd-secret
  csi.storage.k8s.io/node-stage-secret-namespace: default
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: Immediate

---
# 3. Same VolumeReplicationClass (no scheduling on secondary)
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplicationClass
metadata:
  name: rbd-volumereplicationclass
spec:
  provisioner: rbd.csi.ceph.com
  parameters:
    mirroringMode: snapshot
    replication.storage.openshift.io/replication-secret-name: csi-rbd-secret
    replication.storage.openshift.io/replication-secret-namespace: default

---
# 4. Restored PV (claimRef removed)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pvc-restored-from-primary
spec:
  capacity:
    storage: 100Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: csi-rbd-sc
  csi:
    driver: rbd.csi.ceph.com
    volumeHandle: "0001-0024-cluster2-0000000000000001-rbdpool-image-12345"
    volumeAttributes:
      clusterID: cluster2
      pool: rbdpool
      imageName: csi-vol-12345
  # claimRef removed for rebinding

---
# 5. Restored PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-pvc
  namespace: production
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: csi-rbd-sc
  resources:
    requests:
      storage: 100Gi

---
# 6. VolumeReplication (secondary state)
apiVersion: replication.storage.openshift.io/v1alpha1
kind: VolumeReplication
metadata:
  name: database-pvc-replication
  namespace: production
spec:
  volumeReplicationClass: rbd-volumereplicationclass
  replicationState: secondary
  dataSource:
    apiGroup: ""
    kind: PersistentVolumeClaim
    name: database-pvc
```

## Entity Lifecycle

### Normal Operation Lifecycle

```
1. Create Resources     2. Enable Replication    3. Monitor Status
   ┌─────────────┐         ┌───────────────┐         ┌─────────────┐
   │StorageClass │         │VolumeRepl.    │         │Check Status │
   │PVC          │ ──────► │replicationState│ ──────► │Conditions   │
   │Secret       │         │= primary      │         │State        │
   └─────────────┘         └───────────────┘         └─────────────┘
```

### Disaster Recovery Lifecycle

```
1. Backup Resources     2. Restore on DR Site    3. Promote to Primary
   ┌─────────────┐         ┌───────────────┐         ┌─────────────┐
   │kubectl get  │         │Remove claimRef│         │replicationState│
   │pv,pvc -oyaml│ ──────► │Restore PV/PVC │ ──────► │= primary      │
   │             │         │Create VolumeRepl.│      │Wait for Ready │
   └─────────────┘         └───────────────┘         └─────────────┘
```

### Failback Lifecycle

```
1. Demote Primary       2. Promote Original      3. Resume Normal Ops
   ┌─────────────┐         ┌───────────────┐         ┌─────────────┐
   │DR site:     │         │Original site: │         │Original site│
   │replicationState│────► │replicationState│ ──────► │= primary    │
   │= secondary  │         │= primary      │         │DR = secondary│
   └─────────────┘         └───────────────┘         └─────────────┘
```

## Troubleshooting

### Common Issues and Solutions

#### 1. VolumeReplication Stuck in Pending

**Symptoms:**
```yaml
status:
  conditions:
  - type: Completed
    status: "False"
    reason: Error
    message: "failed to enable mirroring"
```

**Possible Causes:**
- CSI driver doesn't have CSI-Addons endpoint enabled
- Missing or incorrect secrets
- Ceph cluster doesn't support mirroring
- Network connectivity issues

**Debug Commands:**
```bash
# Check CSI driver logs
kubectl logs -n ceph-csi csi-rbdplugin-xxxxx -c csi-rbdplugin

# Check CSI-Addons operator logs
kubectl logs -n csi-addons-system csi-addons-controller-manager-xxxxx

# Verify secret exists and is correct
kubectl get secret csi-rbd-secret -o yaml

# Check if VolumeReplicationClass is valid
kubectl describe volumereplicationclass rbd-volumereplicationclass
```

#### 2. PVC Binding Issues During DR

**Symptoms:**
- PVC stuck in `Pending` state on secondary cluster
- PV exists but not bound to PVC

**Solutions:**
```bash
# 1. Verify PV has no claimRef
kubectl get pv pvc-xxxxx -o jsonpath='{.spec.claimRef}'

# 2. If claimRef exists, remove it
kubectl patch pv pvc-xxxxx --type='merge' -p='{"spec":{"claimRef":null}}'

# 3. Verify PVC and PV have matching specifications
kubectl get pvc,pv -o wide
```

#### 3. Replication State Issues

**Symptoms:**
- VolumeReplication shows `Degraded: True`
- Replication not happening between clusters

**Debug Steps:**
```bash
# 1. Check Ceph mirroring status directly
rbd mirror image status pool/image

# 2. Verify network connectivity between clusters
# (depends on Ceph cluster configuration)

# 3. Check VolumeReplication events
kubectl describe volumereplication database-pvc-replication

# 4. Verify schedulingInterval format
# Should be: <number><m|h|d>
```

### Validation Checklist

**Before Disaster Recovery Test:**
- [ ] Both clusters have identical StorageClass
- [ ] Secrets exist and are correct on both clusters
- [ ] VolumeReplicationClass exists on both clusters
- [ ] Network connectivity between Ceph clusters verified
- [ ] RBD mirroring enabled on Ceph pools
- [ ] CSI driver has CSI-Addons endpoint enabled
- [ ] CSI-Addons operator is running

**During Failover:**
- [ ] Applications scaled down on primary cluster
- [ ] Primary VolumeReplication set to `secondary`
- [ ] Secondary cluster PV has `claimRef` removed
- [ ] Secondary VolumeReplication set to `primary`
- [ ] VolumeReplication status shows `Primary` state
- [ ] PVC is `Bound` on secondary cluster

## Best Practices

### Configuration Management

1. **Version Control:** Store all YAML configurations in git
2. **Automation:** Use Helm charts or Kustomize for consistent deployments
3. **Validation:** Test configurations in staging environment first
4. **Documentation:** Document cluster-specific parameters

### Security

1. **Secret Management:** Use external secret management (Vault, Sealed Secrets)
2. **RBAC:** Apply least-privilege access to CSI-Addons resources
3. **Network Security:** Secure Ceph inter-cluster communication
4. **Backup Encryption:** Ensure backup storage is encrypted

### Monitoring

1. **Status Monitoring:** Monitor VolumeReplication conditions
2. **Metrics Collection:** Collect replication lag and health metrics
3. **Alerting:** Alert on replication failures or degraded state
4. **Regular Testing:** Perform periodic disaster recovery drills

## Conclusion

The Kubernetes entities for CSI-Addons replication provide a declarative way to manage disaster recovery for persistent volumes. Understanding the relationships between standard Kubernetes storage objects and CSI-Addons CRDs is crucial for successful implementation and troubleshooting of multi-cluster replication scenarios.