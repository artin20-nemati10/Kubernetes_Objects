## Kubernetes Deployment Yaml File

A simple Deployment that runs three replicas of a NginX web

## Files

- 'deploy.yaml' - Deployment definition

## Requirments

- A Kubernetes cluster (kind or Minikube)
- Kubectl

## usage

Create the Deployment:

```bash
kubectl apply -f deploy.yaml
```

Check the Deployment, ReplicaSet and Pods:

```bash
kubectl get deploy,rs,pods
```

Access nginx at http://localhost:8080 :

```
kubectl port-forward deploy/web-deploy 8080:80
```

Scale to five replicas:

```bash
kubectl scale deploy/web-deploy --replicas=5
```

Update the Nginx image (rolling update) :

```bash
kubectl set image deploy/web-deploy nginx=nginx:1.27.3-alpine
kubectl rollout status deploy/web-deploy
```

View history and roll bask:

```bash
kubectl rollout history deploy/web-deploy
kubectl rollout undo deploy/web-deploy
```

Delete everything:

```bash
kubectl delete -f deploy.yaml
```

## How It Works

Deployment --> ReplicaSet --> Pods

The Deployment manages a ReplicaSet, and the ReplicaSet keeps the desired number of Pods running. When the image changes, the Deployment creates a new ReplicaSet and replaces the Pods gradually.

## Configuration Highlights

- 'replicas: 3' - three Pods at all time
- 'RollingUpdate' with 'maxUnavailable: 1' and 'maxSurge: 1' - updates without downtime
- 'resources.requests' and 'resources.limits' - CPU and Memory control for each container

