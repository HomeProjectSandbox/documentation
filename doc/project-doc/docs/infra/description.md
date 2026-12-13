---
sidebar_position: 1
---

# Home lab infrastructure

The home lab runs primarily on Docker and a single K3s Kubernetes cluster. Some services already run in Kubernetes, while others run directly on Docker on the server.

## Kubernetes and GitOps

Kubernetes lets the home lab deploy updates automatically through GitOps. The Helm charts and Argo CD application manifests are kept in [basicsetup_kubernetes](https://github.com/HomeProjectSandbox/basicsetup_kubernetes). Argo CD compares the cluster with the desired state defined in Git and applies changes automatically for applications with automated sync enabled. The `kube-prometheus-stack` application is configured for automated sync.

## K3s access and updates

The currently installed K3s version is `v1.36.7+k3s1`. The default admin kubeconfig is `/etc/rancher/k3s/k3s.yaml`. The `kubectl` bundled with K3s uses this file by default. See [K3s cluster access](https://docs.k3s.io/cluster-access).

This command was used for an earlier update to `v1.34.13+k3s1`:

```bash
curl -sfL https://get.k3s.io |
  sudo env INSTALL_K3S_VERSION='v1.34.13+k3s1' sh -s - server
```

For future K3s upgrades, set `INSTALL_K3S_VERSION` to the intended release, reuse the server's existing installation options, and upgrade through each intermediate Kubernetes minor version. See [K3s manual upgrades](https://docs.k3s.io/upgrades/manual).

## Docker services

The [homelab_docker services directory](https://github.com/HomeProjectSandbox/homelab_docker/tree/main/services) contains the Docker configurations for server-side services. The server runs only a subset of the services defined there.
