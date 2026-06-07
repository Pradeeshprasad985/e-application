# E-Commerce Application

A simple containerized E-Commerce application built with React and Node.js/Express. This project serves as the application component of a GitOps-based DevOps workflow using Docker, GitHub Actions, GHCR, ArgoCD, and Kubernetes.

---

## Project Structure

```text
ecommerce-app/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
│
├── backend/
│   ├── src/
│   ├── tests/
│   ├── package.json
│   └── Dockerfile
│
└── README.md
```

---

## Technology Stack

### Frontend

* React
* Axios

### Backend

* Node.js
* Express
* CORS

### Testing

* Jest
* Supertest

### Containerization

* Docker

### CI/CD

* GitHub Actions
* GitHub Container Registry (GHCR)

---

## Features

* Product listing API
* React frontend consuming backend APIs
* Dockerized frontend and backend services
* Unit testing with Jest
* CI/CD ready structure
* GitOps deployment ready

---

## Backend Setup

Navigate to backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Start application:

```bash
npm start
```

Application will start on:

```text
http://localhost:3000
```

Test endpoint:

```bash
curl http://localhost:3000/products
```

Expected output:

```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 50000
  },
  {
    "id": 2,
    "name": "Phone",
    "price": 25000
  }
]
```

---

## Running Unit Tests

Navigate to backend directory:

```bash
cd backend
```

Run tests:

```bash
npm test
```

Expected output:

```text
PASS tests/app.test.js
```

---

## Frontend Setup

Navigate to frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start application:

```bash
npm start
```

Application will be available at:

```text
http://localhost:3001
```

---

## Docker Build

### Backend Image

Build image:

```bash
docker build -t ecommerce-backend:v1 backend/
```

Run container:

```bash
docker run -d \
--name ecommerce-backend \
-p 3000:3000 \
ecommerce-backend:v1
```

Verify:

```bash
curl http://localhost:3000/products
```

---

### Frontend Image

Build image:

```bash
docker build -t ecommerce-frontend:v1 frontend/
```

Run container:

```bash
docker run -d \
--name ecommerce-frontend \
-p 80:80 \
ecommerce-frontend:v1
```

Access application:

```text
http://localhost
```

---

## Useful Docker Commands

List images:

```bash
docker images
```

List containers:

```bash
docker ps
```

View logs:

```bash
docker logs ecommerce-backend
```

Stop container:

```bash
docker stop ecommerce-backend
```

Remove container:

```bash
docker rm ecommerce-backend
```

---

## CI/CD Workflow

### Continuous Integration

When a Pull Request is created:

1. Checkout source code
2. Run Gitleaks scan
3. Execute unit tests
4. Validate Docker build
5. Enforce branch protection policies

### Continuous Deployment

When code is merged into the develop branch:

1. Build Docker image
2. Tag image with Git commit SHA
3. Push image to GitHub Container Registry (GHCR)
4. Update image tag in GitOps repository
5. Commit and push manifest changes

---

## Future Enhancements

* MySQL Integration
* Kubernetes Deployment
* ArgoCD GitOps Deployment
* Prometheus Monitoring
* Grafana Dashboards
* Horizontal Pod Autoscaler (HPA)
* SonarQube Integration
* OWASP Dependency Scanning

---

## Author

Pradeesh Prasad

DevOps | AWS | Docker | Kubernetes | Terraform | GitHub Actions
