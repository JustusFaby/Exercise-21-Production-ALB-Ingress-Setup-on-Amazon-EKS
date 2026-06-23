# Exercise 21: Production ALB Ingress Setup on Amazon EKS

## Objective

Expose applications running in Amazon EKS using AWS Application Load Balancer (ALB) and Kubernetes Ingress.

### Implemented Routes

* `/api/*`
* `/admin/*`

---

## Architecture

```text
Internet
    |
    v
AWS Application Load Balancer
    |
    +---- /api ------> api-service
    |
    +---- /admin ----> admin-service
```

---

## Technologies Used

* Amazon EKS
* AWS Load Balancer Controller
* Kubernetes Ingress
* Application Load Balancer (ALB)
* NGINX Containers
* kubectl
* eksctl
* Helm

---

## Implementation Steps

### 1. Created Amazon EKS Cluster

Created an EKS cluster named:

```text
ingress-lab
```

### 2. Installed AWS Load Balancer Controller

Configured:

* IAM OIDC Provider
* IAM Policy
* IAM Service Account
* Helm Installation

Verified controller status using:

```bash
kubectl get pods -n kube-system
```

### 3. Deployed Sample Applications

#### API Application

```bash
kubectl create deployment api-app --image=nginx
kubectl expose deployment api-app --port=80 --name=api-service
```

#### Admin Application

```bash
kubectl create deployment admin-app --image=nginx
kubectl expose deployment admin-app --port=80 --name=admin-service
```

### 4. Created ALB Ingress

Configured path-based routing using Kubernetes Ingress and AWS Application Load Balancer.

Routes:

* `/api`
* `/admin`

### 5. Validation

Verified:

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

Successfully created:

* Application Load Balancer
* Target Groups
* Path-Based Routing Configuration

---

## Results

* AWS Load Balancer Controller installed successfully
* Application Load Balancer provisioned automatically
* Kubernetes Ingress configured successfully
* API application accessible through ALB
* Admin application accessible through ALB
* Target Groups created and registered successfully
* Path-based routing implemented using ALB Ingress

---

## Demo Video

https://drive.google.com/file/d/1fLwESMeVPQHRiYNI40tN6dOwSU7ovXVT/view?usp=sharing

---

## Learning Outcomes

* Amazon EKS Cluster Management
* AWS Load Balancer Controller Setup
* Kubernetes Deployments and Services
* Kubernetes Ingress Configuration
* AWS Application Load Balancer Integration
* Path-Based Routing
* Target Group Registration and Health Checks

---

## Author

Justus Faby Jeyakumar

GitHub: https://github.com/JustusFaby
