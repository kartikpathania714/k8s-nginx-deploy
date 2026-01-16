# Kubernetes Nginx Deployment (Minikube)

This project deploys an NGINX web server on Kubernetes using Minikube.

## Tools Used
- Docker Desktop
- Minikube
- kubectl

## Files
- deployment.yaml
- service.yaml

## Deploy
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
minikube service web-service --url


---

# ✅ 3) Push README to GitHub
```bash
git add README.md
git commit -m "Add README"
git push


