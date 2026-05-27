# Storage Node Mismatch Troubleshooting

## Problem

Browser showed:

403 Forbidden

---

## Root Cause

The pod was running on:

- k8s-master

But storage existed on:

- node1:/mnt/data

Because hostPath storage is node-local, Kubernetes mounted the local directory from the wrong node.

## Solution

Added:

```yaml

nodeName: node1
inside Pod specification.
