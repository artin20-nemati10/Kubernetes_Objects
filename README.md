# Kubernetes Projects

Small, hands-on Kubernetes examples that I wrote while learning DevOps. Each folder is a self-contained project with its own YAML files and README.

## Projects

| # | Project | Concepts |
|---|---------|----------|
| 01 | [Nginx Pod](./00_Pod) | Pod, labels, YAML structure |
| 02 | [Nginx ReplicaSet](./01_ReplicaSet) | ReplicaSet, selectors, self-healing |
| 03 | [Nginx Deployment](./02_Deployment) | Deployment, rolling updates, rollback, resource limits |

## Roadmap

- [ ] Service (ClusterIP, NodePort)
- [ ] ConfigMap and Secret
- [ ] Python + Redis visit counter on Kubernetes
- [ ] Go web server from a custom image
- [ ] Persistent volumes
- [ ] Ingress

## Requirements

- A local Kubernetes cluster ([kind](https://kind.sigs.k8s.io/) or [Minikube](https://minikube.sigs.k8s.io/))
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- Docker

## How to Use

```bash
git clone https://github.com/artin20-nemati10/Kubernetes_Objects.git
cd Kubernetes_Objects/03_Deployment/
kubectl apply -f deploy.yaml
kubectl get pods
```

Each project README explains how to run it and how to clean up.

## YAML Cheat Sheet

Almost every Kubernetes file has these four fields:

```yaml
apiVersion:   # which API version
kind:         # what to create
metadata:     # name and labels
spec:         # the desired state
```

Basic rules: use spaces (never tabs), indent with 2 spaces, and a `-` starts a list item.

## Useful Commands

```bash
kubectl apply -f file.yaml     # create or update
kubectl get pods               # list Pods
kubectl describe pod NAME      # details and events
kubectl logs NAME              # container logs
kubectl delete -f file.yaml    # remove
```

## Notes

- Tested on Ubuntu 24.04 with Docker.
- Built for learning; not production-ready.
