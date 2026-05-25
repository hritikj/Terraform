# 🛒 E-Commerce Microservices Application on Kubernetes

## 📌 Project Overview

This project is a containerized E-Commerce web application built using a microservices architecture and deployed on Kubernetes using Docker and NGINX Ingress.

The application consists of:

* Frontend UI
* Product Service
* Cart Service
* Order Service
* MySQL Database

All services are containerized and orchestrated using Kubernetes deployments, services, and ingress.

---

# 🚀 Tech Stack

| Technology     | Purpose                 |
| -------------- | ----------------------- |
| Docker         | Containerization        |
| Kubernetes     | Container orchestration |
| NGINX Ingress  | Reverse proxy & routing |
| MySQL          | Database                |
| Docker Compose | Local development       |
| YAML           | Kubernetes manifests    |

---

# 🏗️ Architecture

## Architecture Flow

User → NGINX Ingress → Kubernetes Services → Pods → MySQL Database

---

# 📂 Project Structure

```bash
ecommerce-project/
│
├── frontend/
│   ├── Dockerfile
│   └── nginx.conf
│
├── services/
│   ├── product-service/
│   ├── cart-service/
│   └── order-service/
│
├── database/
│   └── init.sql
│
├── k8s/
│   ├── frontend-deployment.yml
│   ├── product-deployment.yml
│   ├── cart-deployment.yml
│   ├── order-deployment.yml
│   ├── mysql-deployment.yml
│   └── ingress.yml
│
└── docker-compose.yml
```

---

# ⚙️ Features

✅ Microservices architecture
✅ Kubernetes deployments and services
✅ NGINX Ingress routing
✅ MySQL integration
✅ Containerized applications using Docker
✅ Scalable pod-based architecture
✅ Reverse proxy implementation
✅ Service discovery using Kubernetes Services

---

# 🐳 Docker Compose Setup

Run the complete application locally using:

```bash
docker compose up --build
```

This will start:

* Frontend
* Product Service
* Cart Service
* Order Service
* MySQL

---

# ☸️ Kubernetes Deployment

## Step 1: Start Kubernetes Cluster

Using:

* Minikube
* Kind
* Docker Desktop Kubernetes
* Amazon EKS

Example:

```bash
minikube start
```

---

## Step 2: Apply Kubernetes Manifests

```bash
kubectl apply -f k8s/
```

---

## Step 3: Verify Deployments

```bash
kubectl get deployments
```

```bash
kubectl get pods
```

```bash
kubectl get services
```

---

# 🌐 Ingress Routing

The application uses NGINX Ingress Controller for routing traffic.

| Path            | Service         |
| --------------- | --------------- |
| `/`             | Frontend        |
| `/products`     | Product Service |
| `/cart`         | Cart Service    |
| `/orders`       | Order Service   |
| `/api/products` | Product API     |
| `/api/cart`     | Cart API        |
| `/api/orders`   | Order API       |

---

# 🔁 Kubernetes Components Used

| Component   | Purpose                   |
| ----------- | ------------------------- |
| Deployment  | Manages pods              |
| Service     | Internal networking       |
| Ingress     | External routing          |
| Pods        | Run containers            |
| ReplicaSets | Maintain desired replicas |

---

# 📈 Scaling the Application

Increase pods using:

```bash
kubectl scale deployment product-service --replicas=3
```

Check pods:

```bash
kubectl get pods
```

---

# 🔐 Reverse Proxy

NGINX acts as a reverse proxy:

* Routes incoming requests
* Balances traffic
* Exposes frontend and APIs
* Improves scalability and security

---

# 🛠️ Useful Kubernetes Commands

## View Pods

```bash
kubectl get pods
```

## View Services

```bash
kubectl get svc
```

## Describe Pod

```bash
kubectl describe pod <pod-name>
```

## View Logs

```bash
kubectl logs <pod-name>
```

## Delete Deployment

```bash
kubectl delete deployment product-service
```

---

# 🔥 Future Enhancements

* CI/CD using Jenkins or GitHub Actions
* Monitoring with Prometheus & Grafana
* AWS EKS deployment
* Horizontal Pod Autoscaler (HPA)
* Helm charts
* Blue-Green deployment
* Canary deployment
* Service Mesh implementation

---

# 📚 Learning Outcomes

Through this project, you can learn:

* Docker containerization
* Kubernetes architecture
* Microservices deployment
* Ingress and reverse proxy
* Scaling applications
* Service communication
* Kubernetes troubleshooting

---

# 👨‍💻 Author

Developed as a hands-on DevOps & Kubernetes learning project for deploying scalable microservices applications.
