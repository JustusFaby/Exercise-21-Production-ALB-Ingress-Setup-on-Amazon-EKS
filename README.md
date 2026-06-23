# Exercise 21: Production ALB Ingress Setup on Amazon EKS

## Objective

Expose three applications running in Amazon EKS using a single AWS Application Load Balancer (ALB) with path-based routing.

### Routes

* `/api/*`
* `/admin/*`
* `/dashboard/*`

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
    |
    +---- /dashboard -> dashboard-service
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

with managed node groups.

---

### 2. Installed AWS Load Balancer Controller

Configured:

* IAM OIDC Provider
* IAM Policy
* IAM Service Account
* Helm Chart Installation

Verified controller status:

```bash
kubectl get pods -n kube-system
```

---

### 3. Deployed Sample Applications

Created three sample applications using NGINX containers:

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

#### Dashboard Application

```bash
kubectl create deployment dashboard-app --image=nginx
kubectl expose deployment dashboard-app --port=80 --name=dashboard-service
```

---

### 4. Created ALB Ingress

Ingress configuration routes traffic based on URL paths:

* `/api`
* `/admin`
* `/dashboard`

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: production-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: /
spec:
  ingressClassName: alb
  rules:
  - http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80

      - path: /admin
        pathType: Prefix
        backend:
          service:
            name: admin-service
            port:
              number: 80

      - path: /dashboard
        pathType: Prefix
        backend:
          service:
            name: dashboard-service
            port:
              number: 80
```

---

## Validation

Verified:

```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

Successfully created:

* Application Load Balancer
* Target Groups
* Path-based routing configuration

---

## Results

* ALB created successfully
* Ingress reconciled successfully
* Path-based routing configured
* API and Admin applications registered behind ALB
* Requests successfully reached backend NGINX containers

---

## Demo Video

Demo Recording:

https://drive.google.com/file/d/1fLwESMeVPQHRiYNI40tN6dOwSU7ovXVT/view?usp=sharing

---

## Learning Outcomes

* Amazon EKS Cluster Management
* AWS Load Balancer Controller Installation
* Kubernetes Services and Deployments
* Kubernetes Ingress Resources
* Application Load Balancer Integration
* Path-Based Routing
* Target Group Health Checks
* Kubernetes Networking

---

## Author

Justus Faby Jeyakumar

GitHub: https://github.com/JustusFaby
