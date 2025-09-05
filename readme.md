# FastAPI Kubernetes Deployment (Simulated)

This project demonstrates a complete CI/CD pipeline for deploying a FastAPI application to Kubernetes using Docker, Helm, and Azure Pipelines — **without requiring access to Docker Hub or a live cluster**. All steps are simulated locally to showcase deployment readiness and infrastructure-as-code principles.

---

## Project Structure
fastapi-k8s-deployment/ 
|-- app/                   # FastAPI source code 
|-- Dockerfile             # Container build instructions 
|-- fastapi-chart/         # Helm chart for Kubernetes deployment 
|-- azure-pipelines.yml    # CI/CD pipeline configuration 
|-- README.md              # Project documentation

---

## Local Simulation Steps

### 1. Build Docker Image Locally

> Simulated without Docker Hub

bash
docker build -t fastapi-app:latest .