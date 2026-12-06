# 🐳 Docker & Containerisation Projects

## About This Repository

A collection of practical containerisation projects implementing multi-container architecture, container networking, persistent storage, image optimisation, horizontal scaling and load balancing.

These projects demonstrate the integration of application services, databases, reverse proxies and container registries using Docker and Docker Compose.

Completed as part of the CoderCo DevOps programme.

## Technologies Used

- Docker & Docker Compose
- Python & Flask
- MySQL
- Redis
- NGINX
- Docker Hub
- Amazon Elastic Container Registry (ECR)
- Git & GitHub

## Projects

### 1. Containerised Flask & MySQL Application

A multi-container application integrating a Flask web service with a MySQL database.

**Key implementations:**

- Built custom Docker images.
- Configured inter-container communication.
- Managed multiple services using Docker Compose.
- Implemented multi-stage builds, reducing local image disk usage by approximately 17.5%.
- Published application images to Docker Hub and AWS ECR.

### 2. DevOps Visit Tracker — Flask & Redis

A horizontally scaled, multi-container web application that tracks page visits using a shared Redis database.

**Key implementations:**

- Persistent data storage using Docker volumes.
- Environment-based application configuration.
- Horizontal scaling across three Flask application instances.
- NGINX reverse proxy and load balancing.
- Shared Redis database across application instances.
- Verified traffic distribution through container logs.

## Application Architecture

```mermaid
flowchart TD
    A[Browser] --> B[NGINX - Port 5002]
    B --> C[Flask Instance 1]
    B --> D[Flask Instance 2]
    B --> E[Flask Instance 3]
    C --> F[(Shared Redis)]
    D --> F
    E --> F
    F --- G[(Persistent Docker Volume)]
```

NGINX distributes incoming requests across three Flask containers. Each application instance connects to a shared Redis database, with a Docker volume providing persistent storage.

## Running the DevOps Visit Tracker

### Prerequisites

- Docker
- Docker Compose

### Clone the repository

```bash
git clone https://github.com/subeydaosman-hub/docker-projects.git
cd docker-projects/flask-redis
```

### Build and start the application

```bash
docker compose up --build -d --scale web=3
```

### Access the application

- Application dashboard: http://localhost:5002
- Visit counter: http://localhost:5002/count

### Stop the application

```bash
docker compose down
```

## Project Showcase

The DevOps Visit Tracker demonstrates multi-container application architecture, persistent storage, horizontal scaling and NGINX load balancing through an interactive dashboard.

### Application Dashboard

![DevOps Visit Tracker](flask-redis/screenshots/dashboard.png)
### Project Overview

![Project Overview](flask-redis/screenshots/about.png)
## Technical Capabilities

- Containerisation
- Docker image management
- Multi-stage builds
- Container networking
- Multi-container architecture
- Persistent data management
- Environment-based configuration
- Container registry management
- Horizontal scaling
- Reverse proxy configuration
- Load balancing
- Technical troubleshooting and debugging
