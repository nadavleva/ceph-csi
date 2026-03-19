# Ceph CSI Replication Testing Clusters

This document describes how Ceph CSI replication testing handles cluster creation, whether it uses actual clusters, and the testing infrastructure setup.

## Table of Contents

- [Testing Approach Overview](#testing-approach-overview)
- [Unit Testing vs Integration Testing](#unit-testing-vs-integration-testing)
- [Mock vs Real Cluster Usage](#mock-vs-real-cluster-usage)
- [E2E Testing Infrastructure](#e2e-testing-infrastructure)
- [Test Cluster Creation](#test-cluster-creation)
- [CI/CD Pipeline](#cicd-pipeline)
- [Local Development Testing](#local-development-testing)

## Testing Approach Overview

Ceph CSI replication testing uses a **multi-layered approach** combining unit tests with mocks, integration tests, and end-to-end tests with real infrastructure:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Testing Pyramid                             │
├─────────────────────────────────────────────────────────────────┤
│  E2E Tests (Real Clusters)        │ • Multi-cluster setup      │
│  ▲ Few, Expensive                 │ • Real Ceph clusters        │
│  │                                │ • Kubernetes clusters       │
├────────────────────────────────────┼─────────────────────────────┤
│  Integration Tests                 │ • Single cluster tests      │
│  ▲ Some, Moderate Cost             │ • Real CSI driver           │
│  │                                │ • Mock external services     │
├────────────────────────────────────┼─────────────────────────────┤
│  Unit Tests (Mocked)              │ • Function-level testing    │
│  ▲ Many, Fast, Cheap               │ • Mocked dependencies       │
│  │                                │ • No real clusters          │
└─────────────────────────────────────────────────────────────────┘
```

## Unit Testing vs Integration Testing

### Unit Testing (Primary Focus)

**Location:** [`internal/csi-addons/rbd/replication_test.go`](../../internal/csi-addons/rbd/replication_test.go)

**Characteristics:**
- **Does NOT use actual clusters**
- **Uses mocked dependencies**
- **Tests individual functions and logic**
- **Fast execution (milliseconds)**
- **Runs in CI on every commit**

**Example Test Structure:**
```go
func TestValidateSchedulingDetails(t *testing.T) {
    // Mock context and parameters - NO real cluster needed
    ctx := context.Background()
    parameters := map[string]string{
        "mirroringMode": "snapshot",
        "schedulingInterval": "1h",
    }
    
    // Test validation logic
    err := validateSchedulingDetails(ctx, parameters)
    assert.NoError(t, err)
}
```

**Mocked Components:**
- Ceph RBD library calls
- gRPC client/server interactions
- Kubernetes API calls
- Storage backend operations

### Integration Testing

**Location:** [`e2e/`](../../e2e/) directory

**Characteristics:**
- **Uses real Kubernetes clusters**
- **Uses real Ceph clusters (when available)**
- **Tests complete workflows**
- **Slower execution (minutes)**
- **Runs in CI with cluster setup**

## Mock vs Real Cluster Usage

### Unit Tests - Mock-Based

**What's Mocked:**
```go
// Example from replication_test.go
type mockRBDVolume struct {
    // Mock implementation of RBD volume operations
}

func (m *mockRBDVolume) GetMirroringInfo(ctx context.Context) (*MirrorInfo, error) {
    // Return mock mirroring status
    return &MirrorInfo{
        State: librbd.MirrorImageEnabled,
        IsPrimary: true,
    }, nil
}
```

**Benefits:**
- **No infrastructure dependencies**
- **Deterministic test results**
- **Fast parallel execution**
- **Test error conditions easily**

### Integration Tests - Real Clusters

**Requirements:**
- Real Kubernetes cluster (minikube, kind, or cloud cluster)
- Real Ceph cluster with RBD mirroring configured
- CSI driver deployed with CSI-Addons

**Test Execution:**
```bash
# Integration tests require real infrastructure
go test -tags=e2e ./e2e/
```

## E2E Testing Infrastructure

### Cluster Architecture for E2E Tests

```
┌─────────────────────┐    ┌─────────────────────┐
│   Primary Cluster   │    │  Secondary Cluster  │
│                     │    │                     │
│ ┌─────────────────┐ │    │ ┌─────────────────┐ │
│ │ Kubernetes      │ │    │ │ Kubernetes      │ │
│ │ + CSI Driver    │ │    │ │ + CSI Driver    │ │
│ │ + CSI-Addons    │ │    │ │ + CSI-Addons    │ │
│ └─────────────────┘ │    │ └─────────────────┘ │
│         │           │    │         │           │
│ ┌─────────────────┐ │    │ ┌─────────────────┐ │
│ │ Ceph Cluster A  │ │◄──►│ │ Ceph Cluster B  │ │
│ │ RBD Mirroring   │ │    │ │ RBD Mirroring   │ │
│ └─────────────────┘ │    │ └─────────────────┘ │
└─────────────────────┘    └─────────────────────┘
           │                           │
           └──── Network Connectivity ──┘
```

### E2E Test Scenarios

**Currently Tested:**
- Single cluster RBD operations
- Volume creation, deletion, expansion
- Snapshot operations
- Volume group snapshots

**Replication E2E Tests (Limited):**
- **No comprehensive multi-cluster E2E tests**
- **Focus on unit tests for replication logic**
- **Integration tests use single cluster**

## Test Cluster Creation

### CI/CD Environment

**GitHub Actions Workflow:**
```yaml
# .github/workflows/ (example structure)
name: E2E Tests
on: [push, pull_request]
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - name: Setup Kubernetes
        uses: helm/kind-action@v1
        with:
          cluster_name: ceph-csi-test
      
      - name: Deploy Ceph
        run: |
          # Deploy minimal Ceph cluster using Rook operator
          kubectl apply -f deploy/examples/rook/
          
      - name: Deploy CSI Driver
        run: |
          # Deploy Ceph CSI with CSI-Addons enabled
          make deploy-csi
          
      - name: Run E2E Tests
        run: go test -v ./e2e/
```

### Local Development Clusters

**Option 1: Minikube with Rook**
```bash
# Start minikube
minikube start --cpus=4 --memory=8192

# Deploy Rook Ceph operator
kubectl create -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/kubernetes/ceph/crds.yaml
kubectl create -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/kubernetes/ceph/common.yaml
kubectl create -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/kubernetes/ceph/operator.yaml

# Deploy Ceph cluster
kubectl create -f https://raw.githubusercontent.com/rook/rook/release-1.12/deploy/examples/kubernetes/ceph/cluster-test.yaml

# Wait for cluster ready
kubectl -n rook-ceph wait --for=condition=ready pod -l app=rook-ceph-mon
```

**Option 2: Kind Cluster**
```bash
# Create kind cluster with specific configuration
kind create cluster --config=scripts/kind-config.yaml

# Deploy CSI driver with CSI-Addons
make deploy-dev
```

**Option 3: Real Cloud Clusters**
```bash
# For comprehensive replication testing
# Setup two separate clusters (AWS, GCP, Azure)
# Configure cross-cluster networking
# Deploy Ceph with inter-cluster mirroring
```

## CI/CD Pipeline

### Automated Testing Stages

**1. Unit Tests (Every commit)**
```bash
# Fast unit tests with mocks
go test ./internal/csi-addons/rbd/
go test ./internal/rbd/
go test ./internal/util/
```

**2. Integration Tests (PR and main branch)**
```bash
# Single cluster integration tests
go test -tags=integration ./e2e/
```

**3. Multi-cluster E2E (Nightly/Release)**
```bash
# Complex multi-cluster scenarios
# Currently manual or limited automation
```

### Test Matrix

**Kubernetes Versions:**
- v1.25.x
- v1.26.x
- v1.27.x
- v1.28.x

**Ceph Versions:**
- Quincy (17.x)
- Reef (18.x)
- Squid (19.x)

**Testing Environments:**
- GitHub Actions (Ubuntu)
- Local development (Multiple OS)
- Cloud providers (AWS, GCP, Azure)

## Local Development Testing

### Quick Unit Tests

```bash
# Run all replication unit tests
cd internal/csi-addons/rbd/
go test -v

# Run specific test
go test -v -run TestValidateSchedulingDetails

# Run with coverage
go test -cover -coverprofile=coverage.out
go tool cover -html=coverage.out
```

### Integration Test Setup

```bash
# 1. Setup local Kubernetes cluster
make setup-k8s

# 2. Deploy Ceph cluster
make deploy-ceph

# 3. Deploy CSI driver
make deploy-csi

# 4. Run integration tests
make test-e2e
```

### Multi-cluster Testing (Advanced)

```bash
# 1. Create two clusters
kind create cluster --name=cluster1
kind create cluster --name=cluster2

# 2. Setup Ceph mirroring between clusters
# (Requires advanced Ceph configuration)

# 3. Deploy CSI with CSI-Addons on both clusters
kubectl --context=cluster1 apply -f deploy/
kubectl --context=cluster2 apply -f deploy/

# 4. Run replication-specific tests
go test -tags=replication ./e2e/
```

## Testing Limitations and Future Plans

### Current Limitations

**Multi-cluster Testing:**
- Limited automated multi-cluster E2E tests
- Complex setup requirements
- Manual testing for comprehensive scenarios

**Replication Testing:**
- Heavy reliance on unit tests with mocks
- Limited real-world multi-cluster validation
- No automated disaster recovery testing

### Future Improvements

**Planned Enhancements:**
1. **Automated Multi-cluster Setup**
   - Terraform/Ansible scripts for cloud deployment
   - Docker Compose for local multi-cluster testing
   - CI integration for multi-cluster E2E tests

2. **Enhanced E2E Coverage**
   - Automated failover/failback testing
   - Network partition simulation
   - Data consistency validation

3. **Performance Testing**
   - Replication throughput measurement
   - Failover time benchmarks
   - Resource usage monitoring

## Best Practices for Development

### Writing Tests

**Unit Tests:**
1. Mock external dependencies
2. Test error conditions thoroughly
3. Use table-driven tests for multiple scenarios
4. Keep tests fast and deterministic

**Integration Tests:**
1. Use real infrastructure when possible
2. Clean up resources after tests
3. Test complete workflows
4. Include negative test cases

### Local Testing

**Before Submitting PR:**
```bash
# 1. Run unit tests
make test-unit

# 2. Run linting
make lint

# 3. Run integration tests (if cluster available)
make test-integration

# 4. Check coverage
make coverage
```

## Conclusion

Ceph CSI replication testing primarily relies on **comprehensive unit testing with mocked dependencies** rather than complex multi-cluster setups. This approach provides:

**Advantages:**
- Fast, reliable testing in CI/CD
- Easy to reproduce test conditions
- Comprehensive error scenario coverage
- Low infrastructure requirements

**Trade-offs:**
- Limited real-world validation
- Manual testing required for complex scenarios
- Dependency on mock accuracy

The testing strategy balances development velocity with quality assurance, using mocks for rapid feedback and reserving real cluster testing for integration validation and manual verification of complex disaster recovery scenarios.