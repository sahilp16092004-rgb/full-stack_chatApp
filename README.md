[![Fork Button](https://img.shields.io/github/forks/sahilp16092004-rgb/full-stack_chatApp?style=social)](https://github.com/sahilp16092004-rgb/full-stack_chatApp/fork)


# Real-Time Chat Application


Welcome to the **Full Stack Realtime Chat App** project, where we're building a scalable and secure real-time chat experience using the latest technologies. Whether you're a seasoned developer or a beginner, we invite you to contribute and be a part of this exciting journey!

## Table of Contents


* [Introduction](#introduction)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Getting Started](#getting-started)
* [Building the Backend](#building-the-backend)
* [Running the Application](#running-the-application)
* [Kubernetes Deployment](#-kubernetes-deployment)
* [Contributing](#contributing)
* [Future Plans](#future-plans)
* [License](#license)

## 📝 Introduction

This project aims to provide a real-time chat experience that's both scalable and secure. With a focus on modern technologies, we're building an application that's easy to use and maintain.

## ✨ Features


* **Real-time Messaging**: Send and receive messages instantly using Socket.io 
* **User Authentication & Authorization**: Securely manage user access with JWT 
* **Scalable & Secure Architecture**: Built to handle large volumes of traffic and data 
* **Modern UI Design**: A user-friendly interface crafted with React and TailwindCSS 
* **Profile Management**: Users can upload and update their profile pictures 
* **Online Status**: View real-time online/offline status of users 


## 🛠️ Tech Stack


* **Backend:** Node.js, Express, MongoDB, Socket.io
* **Frontend:** React, TailwindCSS
* **Containerization:** Docker
* **Orchestration:** Kubernetes
* **Web Server:** Nginx
* **State Management:** Zustand
* **Authentication:** JWT
* **Styling Components:** DaisyUI


### 🔧 Prerequisites


* **[Node.js](https://nodejs.org/)** (v14 or higher)
* **[Docker](https://www.docker.com/get-started)** (for containerizing the app)
* **[Git](https://git-scm.com/downloads)** (to clone the repository)


### 📝 Environment Configuration

Create a `.env` file in the root directory with the following configuration:

```env
# Database Configuration
MONGODB_URI=mongodb://root:admin@mongo:27017/chatApp?authSource=admin&retryWrites=true&w=majority

# JWT Configuration
JWT_SECRET=your_jwt_secret_key

# Server Configuration
PORT=5001
NODE_ENV=production
```

> **Note:** 
> - Replace `your_jwt_secret_key` with a strong secret key
> - For local development without Docker, change `MONGODB_URI` to `mongodb://localhost:27017/chatApp`
> - You can use command ```echo "Text what you want" | base64

### Clone the Repository

```bash
git clone https://github.com/sahilp16092004-rgb/full-stack_chatApp.git
```

🏗️ Build and Run the Application

Follow these steps to build and run the application:

1. Build & Run the Containers:

```bash
cd full-stack_chatApp
```
```bash
docker-compose up -d --build
```

2. Access the application in your browser:

```
http://localhost
```
---

## 🛠️ Getting Started

Follow these simple steps to get the project up and running on your local Host using docker.

```bash
git clone https://github.com/sahilp16092004-rgb/full-stack_chatApp.git
```

```bash
cd full-stack_chatApp
```
## Create a Docker network:

```bash
docker network create full-stack
```

## 🛠️ Building the Frontend

```bash
cd frontend
```

```bash
docker build -t full-stack_frontend .
```

### Run the Frontend container:

```bash
docker run -d --network=full-stack  -p 5173:5173 --name frontend full-stack_frontend:latest
```
#### The frontend will now be accessible on port 5173.


## Run the MongoDB Container:

```bash
docker run -d -p 27017:27017 --name mongo mongo:latest
```
---

## 🛠️ Building the Backend

```bash
cd backend
```

### Build the Backend image:

```bash
docker build -t full-stack_backend .
```

### Run the Backend container:

```bash
docker run -d --network=full-stack --add-host=host.docker.internal:host-gateway -p 5001:5001 --env-file .env full-stack_backend
```
#### This will build and run the backend container, exposing the backendAPI on port 5001.

`Backend API: http://localhost:5001`

### To Verify the conncetion between backend and databse:
```bash
docker-compose logs -f
```

### Once the backend and frontend containers are running, you can access the application in your browser:

`Frontend: http://localhost`


You can now interact with the real-time chat app and start messaging!

---



## ☸️ Kubernetes Deployment

The application is also deployed using Kubernetes. The manifests are available in the `k8s/` directory.

### Kubernetes resources

| Resource | Purpose |
|---|---|
| Namespace | Groups the application resources in the `chat-app` namespace |
| Frontend Deployment and Service | Runs the frontend container and exposes it inside the cluster |
| Backend Deployment and Service | Runs the backend API and exposes it inside the cluster |
| MongoDB Deployment and Service | Runs MongoDB and provides an internal service endpoint |
| PersistentVolume (PV) | Defines storage for MongoDB data |
| PersistentVolumeClaim (PVC) | Requests persistent storage for MongoDB |
| Ingress | Routes incoming HTTP traffic to the frontend and backend services |
| Kubernetes Secret | Supplies the JWT secret to the backend |

### Prerequisites

- A running Kubernetes cluster (for example, Minikube).
- `kubectl` installed and configured to access the cluster.
- An Ingress controller. For Minikube, you can enable the NGINX Ingress add-on.
- Access to the container images referenced in the deployment manifests.

### Deploy to Kubernetes

Run these commands from the project root directory.

**1. Start your cluster**

For Minikube:

```bash
minikube start
minikube addons enable ingress
```

**2. Create the application namespace**

```bash
kubectl apply -f k8s/namespace.yml
```

**3. Create the JWT Kubernetes Secret**

The `secrets.yml` file is intentionally not included in the repository. Create the Secret in your own cluster using a private JWT value:

```bash
kubectl create secret generic chatapp-secrets \
  --namespace chat-app \
  --from-literal=jwt="REPLACE_WITH_YOUR_JWT_SECRET"
```

Run this command once for a new cluster. Do not commit real secrets or credentials to GitHub.

**4. Create MongoDB storage**

```bash
kubectl apply -f k8s/mongodb-pv.yml
kubectl apply -f k8s/mongodb-pvc.yml
```

**5. Deploy MongoDB, backend, and frontend**

```bash
kubectl apply -f k8s/mongodb-deployment.yml
kubectl apply -f k8s/mongodb-service.yml

kubectl apply -f k8s/backend-deployment.yml
kubectl apply -f k8s/backend-service.yml

kubectl apply -f k8s/frontend-deployment.yml
kubectl apply -f k8s/frontend-service.yml
```

**6. Configure Ingress**

Before applying the Ingress manifest, make sure the host configured in `k8s/ingress.yml` matches the hostname you intend to use and that your local DNS or hosts-file entry points to your cluster's Ingress address.

```bash
kubectl apply -f k8s/ingress.yml
```

For Minikube, get the cluster IP with:

```bash
minikube ip
```

If you use a local hostname, map that IP and hostname in your operating system's hosts file. The sample Ingress manifest currently uses `chat-spp.com`; change it if you use a different hostname.

### Verify the deployment

```bash
kubectl get pods -n chat-app
kubectl get services -n chat-app
kubectl get pvc -n chat-app
kubectl get ingress -n chat-app
```

To inspect application logs:

```bash
kubectl logs -n chat-app deployment/backend-deplyoment
kubectl logs -n chat-app deployment/frontend-deplyoment
kubectl logs -n chat-app deployment/mongodb-deplyoment
```

### Important security and storage notes

- Review the Kubernetes manifests before applying them. In particular, replace the sample MongoDB username/password and connection-string credentials in the MongoDB and backend deployment manifests with your own values.
- Do not commit `k8s/secrets.yml`, `.env` files, JWT values, database passwords, or other credentials. The repository's `.gitignore` excludes the local `k8s/secrets.yml` file, but credentials written directly inside other YAML manifests must also be removed or replaced before publishing.
- The supplied MongoDB PersistentVolume uses `hostPath`, which is suitable for a local development cluster such as Minikube. For a production or multi-node cluster, use an appropriate persistent storage solution for that environment.
- The frontend and backend container image names and ports are defined in the deployment and service manifests. Update them if you build or publish different images.

---



### 🤝 Contributing


We welcome contributions from DevOps & Developer of all skill levels! Here's how you can contribute:

**Report bugs:** If you encounter any bugs or issues, please open an issue with detailed information.
**Suggest features:** Have an idea for a new feature? Open an issue to discuss it with the community.
**Submit pull requests:** If you have a fix or a feature you'd like to contribute, submit a pull request. Ensure your changes pass any linting or tests, if applicable.

### 🌐 Join the Community

We invite you to join our community of developers and contributors. Let's work together to build an amazing real-time chat application!

* **Star this repository** to show your support
* **Fork this repository** to contribute to the project
* **Open an issue** to report bugs or suggest features
* **Submit a pull request** to contribute code changes

## 🔮 Future Plans


This project is evolving, and here are a few exciting things on the horizon:

* [ ] **CI/CD Pipelines:** Implement Continuous Integration and Continuous Deployment pipelines to automate testing and deployment.
* [ ] **Feature Expansion:** Add more features like group chats, media sharing, and user status updates.
* **Stay tuned for updates as we continue to improve and expand this project!**

---

## 📚 Project Snapshots:

![Settings](frontend/public/settings.png)

![chat](frontend/public/chat.png)

![logout](/frontend/public/logout.png)

![Login](/frontend/public/login.png)



## 📜 License


This project is licensed under the MIT License. See the LICENSE file for more details.
