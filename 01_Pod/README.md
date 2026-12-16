# Kubernetes Pod Example

A simple Pod that runs an Nginx web server.

## Files

- 'Pod.yaml' - Pod definition

## Requirments

- A Kubernetes cluster (kind of Minikube or Kubeadm)
- Kubectl

## Usage

Create the Pod:

```bash
kubectl apply -f Pod.yaml
```

Check its status:
```bash
kubectl get pods
kubectl describe pod web
```

Access Nginx at http://localhost:8080 :

```bash
kubectl port-forward pod/web 8080:80
```

Delete the Pod:

```bash
kubectl delete -f Pod.yaml
```

## Important Knowledge

- The four main fields: 'apiVersion', 'kind', 'metadata', 'spec'
- How labels identify a Pod
- A standalone Pod is not recreated after deletion

