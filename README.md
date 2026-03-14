🚀 Kubernetes HPA Autoscaling Project
This project demonstrates how to deploy a Flask web application on Kubernetes and automatically scale pods using the Horizontal Pod Autoscaler based on CPU utilization.

The system automatically increases the number of pods when the application load increases and reduces pods when the load decreases.

📌 Project Overview
In modern cloud‑native environments, applications must handle varying traffic loads efficiently.
This project shows how Kubernetes can automatically scale application pods depending on CPU usage.

The application is deployed using Deployment, exposed using a Service, and scaled automatically using Horizontal Pod Autoscaler (HPA).

🏗 Architecture
User Request
     │
     ▼
Load Generator
     │
     ▼
Kubernetes Service
     │
     ▼
Flask Application Pods
     │
     ▼
Horizontal Pod Autoscaler
     │
     ▼
Auto Scaling (1 → 10 Pods)
⚙️ Technologies Used
🐳 Docker

☸️ Kubernetes

🌐 Flask

📈 Horizontal Pod Autoscaler

📂 Project Structure
kubernetes-hpa-project
│
├── deployment.yaml
├── service.yaml
├── hpa.yaml
├── README.md
└── screenshots
    ├── pods.png
    ├── hpa.png
🚀 Deployment Steps
1️⃣ Deploy Application
kubectl apply -f deployment.yaml
2️⃣ Expose Service
kubectl expose deployment flask-deployment --port=5000 --type=ClusterIP
3️⃣ Create Autoscaler
kubectl autoscale deployment flask-deployment --cpu-percent=50 --min=1 --max=10
📊 Verify Autoscaling
Check running pods

kubectl get pods
Check autoscaler

kubectl get hpa
Check CPU usage

kubectl top pods
🔥 Generate Load
Run a load generator container:

kubectl run -i --tty load-generator --rm --image=busybox -- /bin/sh
Inside container:

while true; do wget -q -O- http://flask-deployment:5000; done
This will increase CPU usage and Kubernetes will automatically scale pods.
