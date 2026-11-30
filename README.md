# SkyDish – Food Delivery Microservices

A cloud‐native, microservices‐based food ordering & delivery platform.  
Supports four roles: Customer, Restaurant Admin, Delivery Personnel, Super Admin.


## About this repository

**This is a team project.** The application was built by the SkyDish team listed in [members.md](members.md), in the original repository [R-Tharanka/Food-Delivery-Microservices](https://github.com/R-Tharanka/Food-Delivery-Microservices).

**My contribution ([Chiranjeevi Pasupuleti](https://github.com/221FA04030)) is the DevOps layer:**
- Dockerfiles for each service and a Docker Compose setup
- Kubernetes manifests and a Helm chart (`helm/skydash`) with ingress, autoscaling and Prometheus ServiceMonitors
- A GitHub Actions pipeline that builds only changed services, tags images with the commit SHA, pushes to Docker Hub and deploys with Helm
- Logging with Grafana Alloy and Loki, and metrics with Prometheus and Grafana

Details: **[DEVOPS.md](DEVOPS.md)**. The sections below are the team's original application documentation.

---

## Table of Contents

1. [Overview](#overview)  
2. [Tech Stack](#tech-stack)  
3. [Prerequisites](#prerequisites)  
4. [Repository Layout](#repository-layout)  
5. [Environment Variables](#environment-variables)  
6. [Running Locally with Docker Compose](#running-locally-with-docker-compose)  
7. [Running on Kubernetes](#running-on-kubernetes)  
8. [Microservices & Endpoints](#microservices--endpoints)  
9. [Frontend Setup](#frontend-setup)  
10. [Testing & Linting](#testing--linting)  
11. [Troubleshooting Tips](#troubleshooting-tips)  

---

## 1. Overview

- **Customers** can browse restaurants, add to cart, place orders, and track deliveries.  
- **Restaurant Admins** manage their menus, view and update orders.  
- **Delivery Personnel** accept assignments, update statuses, and share real‐time location.  
- **Super Admin** oversees all users and restaurants.

Microservices:
1. **Auth Service** (Port 4000)  
2. **Restaurant Service** (Port 5002)  
3. **Order Service** (Port 5005)  
4. **Delivery Service** (Port 5003)  
5. **Payment Service** (Port 5004)  
6. **Frontend** (Port 3000)

---

## 2. Tech Stack

- **Frontend**: React, React Router, Axios, Tailwind/CSS  
- **Backend**: Node.js, Express.js  
- **Database**: MongoDB Atlas (Mongoose)  
- **Auth**: JWT & bcrypt  
- **Realtime**: Socket.IO  
- **Payments**: Stripe  
- **Notifications**: Twilio (SMS), Resend (Email)  
- **Containerization**: Docker Compose  
- **Orchestration**: Kubernetes (YAML manifests)  
- **API Docs**: Swagger (Payment Service)  

---

## 3. Prerequisites

- Node.js v14+ & npm  
- Docker & docker-compose  
- Kubernetes & kubectl (for local cluster)  
- MongoDB URI (Atlas or self‐hosted)  
- API keys for:
  - JWT_SECRET  
  - STRIPE_SECRET_KEY & STRIPE_WEBHOOK_SECRET  
  - TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_PHONE_NUMBER  
  - RESEND_API_KEY  

---

## 4. Repository Layout

```
/  
├── backend/  
│   ├── auth-service/  
│   ├── restaurant-service/  
│   ├── order-service/  
│   ├── delivery-service/  
│   └── payment-service/  
├── frontend/  
│   └── src/  
├── k8s/               # Kubernetes manifests (secrets, deployments, services)  
├── docker-compose.yml  
├── readme.txt          # ← this file  
├── submission.txt      # GitHub & demo links  
└── members.txt         # Team member details  
```

---

## 5. Environment Variables

Create a `.env` file in the **project root** with:

```dotenv
# MongoDB (shared)
MONGO_URI=<your_mongo_uri>

# Auth Service (4000)
AUTH_PORT=4000
JWT_SECRET=<your_jwt_secret>
JWT_EXPIRES_IN=7d

# Restaurant Service (5002)
REST_PORT=5002

# Order Service (5005)
ORDER_PORT=5005

# Delivery Service (5003)
DELIVERY_PORT=5003

# Payment Service (5004)
PAY_PORT=5004
STRIPE_SECRET_KEY=<sk_test_...>
STRIPE_WEBHOOK_SECRET=<whsec_...>
TWILIO_ACCOUNT_SID=<AC...>
TWILIO_AUTH_TOKEN=<...>
TWILIO_PHONE_NUMBER=<+...>
RESEND_API_KEY=<re_...>
```

And in `frontend/.env`:

```dotenv
REACT_APP_BACKEND_URL=http://localhost:4000
REACT_APP_STRIPE_PUBLISHABLE_KEY=<pk_test_...>
```

---

## 6. Running Locally with Docker Compose

From repo root:

```bash
docker-compose up --build
```

- MongoDB container → `mongodb://mongo:27017`
- Services available on ports 4000, 5002, 5003, 5004, 5005
- Frontend → `http://localhost:3000`

---

## 7. Running on Kubernetes

The recommended path is the Helm chart; see [DEVOPS.md](DEVOPS.md#deploying-it-yourself).

For the payment service's standalone manifests, create its Secret first. See [`backend/payment-service/k8s/secrets.example.yaml`](backend/payment-service/k8s/secrets.example.yaml); never commit real values.

```bash
kubectl apply -f backend/payment-service/k8s/deployment.yaml
kubectl apply -f backend/payment-service/k8s/service.yaml
```

Verify pods/services:

```bash
kubectl get pods
kubectl get svc
```

---

## 8. Microservices & Endpoints

### 8.1 Auth Service (http://localhost:4000)
- **POST** `/api/auth/register/customer`
- **POST** `/api/auth/login`
- **GET** `/api/auth/customer/me` (JWT protect)
- **PATCH** `/api/auth/customer/me`

### 8.2 Restaurant Service (:5002)
- **POST** `/api/restaurant/register`
- **POST** `/api/restaurant/login`
- **GET** `/api/restaurant/profile`
- **PUT** `/api/restaurant/update`

#### Food Items:
- **POST** `/api/food-items/create`
- **GET** `/api/food-items/all`
- **PUT** `/api/food-items/:id`
- **DELETE** `/api/food-items/:id`

### 8.3 Order Service (:5005)
- **POST** `/api/orders`
- **GET** `/api/orders`
- **GET** `/api/orders/:id`
- **PATCH** `/api/orders/:id`
- **DELETE** `/api/orders/:id`
- **WebSocket event**: `orderStatusUpdate`

### 8.4 Delivery Service (:5003)
- **POST** `/api/delivery/create`
- **GET** `/api/delivery`
- **GET** `/api/delivery/:id`
- **PUT** `/api/delivery/:id/status`
- **WebSocket event**: `location-update`

### 8.5 Payment Service (:5004)
- **POST** `/api/payment/process`
- **GET** `/api/payment/status/:orderId`
- **POST** `/api/payment/webhook` (Stripe webhook)
- **Swagger UI**: `http://localhost:5004/api-docs`

---

## 9. Frontend Setup

```bash
cd frontend
npm install
npm start
```

Visit `http://localhost:3000`.

Login/Register pages under `/auth/login` and `/auth/register`.

---

## 10. Testing & Linting

### Backend (in each `backend/*` folder):

```bash
npm test
npm run lint
```

### Frontend:

```bash
cd frontend
npm test
```

---

## 11. Troubleshooting Tips

- **CORS errors**: Ensure each service uses:

```javascript
app.use(cors({ origin: "http://localhost:3000" }));
```

- **MongoDB connectivity**: Whitelist `0.0.0.0/0` in Atlas for development.

- **Stripe webhooks (local)**:

```bash
stripe listen --forward-to localhost:5004/api/payment/webhook
```

---



