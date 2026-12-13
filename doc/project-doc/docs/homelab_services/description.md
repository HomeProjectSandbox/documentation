---
sidebar_position: 1
---


My image list (automatically updated)

## Kubernetes services

The home lab's Kubernetes service definitions are in [basicsetup_kubernetes](https://github.com/HomeProjectSandbox/basicsetup_kubernetes/tree/main/kubernetes).

- **Argo CD** manages GitOps deployments to the K3s cluster. [Argo CD setup and access instructions](https://github.com/HomeProjectSandbox/basicsetup_kubernetes/blob/main/kubernetes/argocd/README.md)
- **kube-prometheus-stack** provides Prometheus for metrics collection and Grafana for dashboards. [Argo CD application manifest](https://github.com/HomeProjectSandbox/basicsetup_kubernetes/blob/main/kubernetes/argocd_applications/apps/kube-prometheus-stack.yaml) · [Prometheus and Grafana Helm values](https://github.com/HomeProjectSandbox/basicsetup_kubernetes/blob/main/kubernetes/monitoring_prometheusStack/monitoringPrometheusStack/values.yaml)
