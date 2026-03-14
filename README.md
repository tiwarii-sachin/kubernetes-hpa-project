# Kubernetes HPA Autoscaling Project

This project demonstrates how to deploy a Flask application on Kubernetes 
and automatically scale pods using Horizontal Pod Autoscaler based on CPU usage.

## Technologies
- Kubernetes
- Docker
- Flask
- Horizontal Pod Autoscaler

## Commands Used
kubectl apply -f deployment.yaml
kubectl expose deployment flask-deployment --port=5000 --type=ClusterIP
kubectl autoscale deployment flask-deployment --cpu-percent=50 --min=1 --max=10
