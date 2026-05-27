## Project Overview

This project shows how Kubernetes manages persistent storage and external access for a containerized application.

It includes:

- PersistentVolume (PV) creation using hostPath
- PersistentVolumeClaim (PVC) binding
- NGINX deployment with mounted persistent storage
- NodePort service for external access
- Real troubleshooting of storage-node mismatch issues

---

## Architecture

```text
Browser
   ↓
NodePort Service (32384)
   ↓
NGINX Pod
   ↓
PersistentVolumeClaim (PVC)
   ↓
PersistentVolume (PV)
   ↓
hostPath Storage (/mnt/data)
   ↓
Node1 Local Disk
```

---

## Cluster Details

| Component | Details |
|----------|--------|
| Kubernetes Version | v1.35.5 |
| Runtime | containerd |
| OS | Ubuntu 24.04 |
| Cluster Setup | kubeadm |
| Storage Type | hostPath |
| Service Type | NodePort |

---

## Cluster Nodes

| Node | Role | IP Address |
|------|------|------------|
| k8s-master | Control Plane | 192.168.40.131 |
| node1 | Worker Node | 192.168.40.132 |
| node2 | Worker Node | 192.168.40.133 |

---

## Project Structure

```text
manifests/
├── persistent-volume.yaml
├── persistent-volume-claim.yaml
├── nginx-pod.yaml
└── nodeport-service.yaml
```

---

## Deployment Steps

### 1. Create PersistentVolume

```bash
kubectl apply -f manifests/persistent-volume.yaml
```

---

### 2. Create PersistentVolumeClaim

```bash
kubectl apply -f manifests/persistent-volume-claim.yaml
```

---

### 3. Deploy NGINX Pod

```bash
kubectl apply -f manifests/nginx-pod.yaml
```

---

### 4. Create NodePort Service

```bash
kubectl apply -f manifests/nodeport-service.yaml
```

---

## Verification Commands

```bash
kubectl get pods -o wide
kubectl get pv,pvc
kubectl get svc
kubectl describe svc task-pv-svc
```

---

## Access Application

Open in browser:

```text
http://<NODE-IP>:32384
```

Example:

```text
http://192.168.40.131:32384
```

Expected output:

```text
Hello from Kubernetes storage in Node1
```

---

## Real-World Issue & Fix

### Problem

Browser showed:

```
403 Forbidden (nginx)
```

---

### Root Cause

- Pod was scheduled on `k8s-master`
- Storage existed on `node1:/mnt/data`
- hostPath volume is node-local

So Kubernetes mounted wrong local directory.

---

### Solution

Forced pod scheduling:

```yaml
spec:
  nodeName: node1
```

This ensured correct storage binding.

---

## Key Learnings

- hostPath storage is node-specific (not shared)
- Pod scheduling directly affects storage behavior
- PVC does not guarantee node alignment
- NodePort exposes service on all nodes
- Debugging requires checking:
  - pod location
  - volume mount
  - node filesystem

---

## Limitations

This setup is for learning only.

hostPath is NOT production-grade storage because:

- No replication
- No failover
- Node dependency
- No distributed storage layer

---

## Production Alternatives

- NFS
- Ceph
- Longhorn
- OpenEBS
- Cloud managed disks (EBS / PD / Azure Disk)

---

## Skills Demonstrated

- Kubernetes Storage Management
- Persistent Volume Lifecycle
- Service Exposure (NodePort)
- Pod Scheduling Control
- Linux Filesystem Integration
- Troubleshooting Kubernetes Workloads
- Multi-node Cluster Operations

---

## Author

Kubernetes Lab Project – Multi-node Cluster Showcase

---