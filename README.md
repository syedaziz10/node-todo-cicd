# Node.js Service — CI/CD Delivery

A small Node.js web service used as the workload for a complete delivery pipeline: Jenkins CI with SonarQube analysis, Docker packaging, and Kubernetes deployment via Kustomize overlays. The application is intentionally simple; the pipeline around it is the point.

## Pipeline

```mermaid
flowchart LR
    A[Commit] --> B[Jenkins build & test]
    B --> C[SonarQube analysis]
    C -->|quality gate| D[Docker image]
    D --> E[Registry]
    E --> F[Kubernetes via Kustomize]
```

## Layout

- `app.js`, `views/` — Express application
- `Jenkinsfile` — pipeline definition
- `sonar-project.properties` — SonarQube project configuration
- `Dockerfile`, `docker-compose.yaml` — container packaging and local run
- `k8s/`, `kustomize/` — Kubernetes manifests and environment overlays
- `terraform/` — supporting infrastructure

## Running locally

```bash
docker compose up --build
# or
docker build -t node-todo-cicd .
docker run -p 8000:8000 node-todo-cicd
```

Without Docker (Node.js 18+):

```bash
npm install
node app.js
```

## Deployment

```bash
kubectl apply -k kustomize/overlays/<environment>
kubectl get pods,svc
```
