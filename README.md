# AI-Powered Todo Chatbot - Cloud Native Deployment

This project implements a cloud-native Todo Chatbot application with frontend and backend components, deployed using Kubernetes, Helm, and AI-powered tools.

## Architecture

- **Frontend**: Simple React-based UI served by Node.js/Express
- **Backend**: Flask API with in-memory storage for todos
- **Deployment**: Kubernetes with Helm charts
- **Containerization**: Docker with AI-assisted operations (Gordon)
- **Orchestration**: Minikube for local deployment

## Prerequisites

- Docker Desktop with AI features (Gordon) enabled
- Minikube
- kubectl
- Helm 3
- kubectl-ai and Kagent (optional, for AI-assisted operations)

## Project Structure

```
├── backend/                 # Flask backend application
│   ├── app.py              # Main Flask application
│   ├── requirements.txt    # Python dependencies
│   └── Dockerfile          # Docker configuration
├── frontend/                # Frontend application
│   ├── index.html          # Main HTML file
│   ├── server.js           # Node.js server
│   ├── package.json        # Node.js dependencies
│   └── Dockerfile          # Docker configuration
├── helm-chart/              # Helm charts
│   └── todo-chatbot/       # Todo Chatbot Helm chart
│       ├── Chart.yaml      # Chart metadata
│       ├── values.yaml     # Default configuration values
│       └── templates/      # Kubernetes manifest templates
├── docker-compose.yml       # Docker Compose configuration
├── deploy.sh                # Linux/Mac deployment script
├── deploy.bat               # Windows deployment script
└── main.py                  # Main application entry point
```

## Setup Instructions

### 1. Enable Docker AI Features (Gordon)

1. Install Docker Desktop 4.53+
2. Go to Settings > Experimental Features
3. Enable "Docker AI" (Gordon)
4. Restart Docker Desktop

Check Gordon capabilities:
```bash
docker ai "What can you do?"
```

### 2. Local Development

Run the application locally:

```bash
# Navigate to project directory
cd phase-4-todo-chatbot

# Install backend dependencies
cd backend
pip install -r requirements.txt
python app.py

# In another terminal, install frontend dependencies
cd frontend
npm install
npm start
```

### 3. Containerization with Docker AI (Gordon)

Build images using Docker AI:

```bash
# Build backend with AI assistance
docker ai "create a Dockerfile for a Python Flask application with gunicorn"

# Build frontend with AI assistance
docker ai "create a Dockerfile for a Node.js Express application"

# Build images
docker build -t todo-frontend:latest ./frontend
docker build -t todo-backend:latest ./backend
```

### 4. Kubernetes Deployment

#### Option A: Using the deployment scripts

For Windows:
```bash
# Run the deployment script
./deploy.bat
```

For Linux/Mac:
```bash
# Make the script executable and run
chmod +x deploy.sh
./deploy.sh
```

#### Option B: Manual deployment

1. Start Minikube:
```bash
minikube start --driver=docker
```

2. Build images in Minikube's Docker environment:
```bash
eval $(minikube docker-env)  # On Windows: minikube docker-env | Invoke-Expression
docker build -t todo-frontend:latest ./frontend
docker build -t todo-backend:latest ./backend
```

3. Deploy with Helm:
```bash
helm upgrade --install todo-chatbot ./helm-chart/todo-chatbot
```

4. Access the application:
```bash
minikube service todo-chatbot-frontend --url
```

### 5. AI-Assisted Kubernetes Operations

Use kubectl-ai and Kagent for intelligent Kubernetes operations:

```bash
# Deploy with AI assistance
kubectl-ai "deploy the todo frontend with 2 replicas"

# Scale with AI assistance
kubectl-ai "scale the backend to handle more load"

# Troubleshoot with AI assistance
kubectl-ai "check why the pods are failing"

# Analyze cluster with Kagent
kagent "analyze the cluster health"
kagent "optimize resource allocation"
```

## Testing the Application

Once deployed, you can:

1. Access the frontend UI at the provided URL
2. Add, update, and delete todos
3. Verify backend API endpoints:
   - GET `/api/todos` - Get all todos
   - POST `/api/todos` - Create a new todo
   - PUT `/api/todos/{id}` - Update a todo
   - DELETE `/api/todos/{id}` - Delete a todo
   - GET `/health` - Health check

## Helm Chart Configuration

The Helm chart supports customization through values.yaml:

```yaml
frontend:
  replicaCount: 1
  image:
    repository: todo-frontend
    tag: "latest"
  service:
    type: ClusterIP
    port: 3000

backend:
  replicaCount: 1
  image:
    repository: todo-backend
    tag: "latest"
  service:
    type: ClusterIP
    port: 5000
```

## Troubleshooting

1. **Minikube won't start**:
   - Ensure Docker is running
   - Try with different drivers: `minikube start --driver=hyperv` (Windows)

2. **Images not building**:
   - Ensure you're using Minikube's Docker environment: `eval $(minikube docker-env)`
   - Check Dockerfile syntax

3. **Services not accessible**:
   - Check if pods are running: `kubectl get pods`
   - Check service configuration: `kubectl get services`
   - Check logs: `kubectl logs <pod-name>`

## Clean Up

To remove the deployment:
```bash
helm uninstall todo-chatbot
minikube stop
minikube delete
```

## Features

- ✅ Cloud-native architecture with microservices
- ✅ Containerized applications with Docker
- ✅ Kubernetes orchestration with Minikube
- ✅ Package management with Helm charts
- ✅ AI-assisted Docker operations (Gordon)
- ✅ AI-assisted Kubernetes operations (kubectl-ai, Kagent)
- ✅ Health checks and monitoring
- ✅ Scalable architecture
- ✅ CORS-enabled API for frontend communication