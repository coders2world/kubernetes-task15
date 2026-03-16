# Task 15: Kubernetes Setup + First Pod Deployment

## Tools Used
- Minikube v1.38.1
- kubectl v1.34.1
- Docker Desktop v29.2.1

## Steps Performed
1. Verified Minikube and kubectl installation
2. Started Kubernetes cluster using Minikube
3. Explored cluster using kubectl cluster-info and kubectl get nodes
4. Created nginx Pod using YAML definition
5. Applied YAML and confirmed Pod creation
6. Checked Pod lifecycle using kubectl get pods and kubectl describe
7. Exec'd into Pod and verified nginx is running
8. Deleted and recreated Pod to observe Kubernetes reproducibility

## Pod YAML
The pod.yml file defines a simple nginx Pod with:
- Container image: nginx:latest
- Port: 80
- Labels: app=nginx

## Screenshots
Screenshots are in the /screenshots folder.

## Key Commands Used
minikube start --driver=docker
kubectl apply -f pod.yml
kubectl get pods -o wide
kubectl describe pod nginx-pod
kubectl exec -it nginx-pod -- /bin/bash
kubectl delete pod nginx-pod
