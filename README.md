# Flask-Redis Kubernetes Scalable App

This project demonstrates a full-stack Python Flask application connected to a Redis database, orchestrated using Kubernetes (Minikube).

## Features
* **Containerization:** Dockerized Flask and Redis services.
* **Orchestration:** Managed by Kubernetes with 5 replicas for high availability.
* **Monitoring:** Integrated with K8s Dashboard and Metrics Server.
* **Auto-healing:** K8s automatically restarts pods if they fail.

## How to Run
1. Start Minikube: `minikube start --driver=docker`
2. Apply Configs: `kubectl apply -f .`
3. Access App: `minikube service flask-service`

## Scaling
The app is scaled using:
`kubectl scale deployment flask-app --replicas=5`
