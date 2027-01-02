# Phase 1 — Development Setup
## Overview
Phase 1 establishes the application foundation and Kubernetes
development environment for the Kubernetes Mastery project.
The frontend and backend run directly on AWS EC2, while PostgreSQL
runs inside the Kubernetes development cluster.
## Application Architecture
```text
USER
|
v
React + Vite
|
| HTTP
v
Python + FastAPI
|
| PostgreSQL Protocol
v
PostgreSQL
```
## Technology Stack
| Component | Technology |
|---|---|
| Frontend | React + Vite |
| Backend | Python + FastAPI |
| Database | PostgreSQL |
| Infrastructure | AWS EC2 |
| Operating System | Amazon Linux |
| Kubernetes | kubeadm-based development cluster |
| Version Control | Git |
| Remote Repository | GitHub |
## Development Architecture
```text
AWS EC2 — Amazon Linux
|
+-- React + Vite Development Server
| Port: 5173
|
+-- FastAPI Development Server
| Port: 8000
|
+-- kubectl port-forward
| Local Port: 15432
|
+-- Kubernetes Development Cluster
|
+-- Namespace: kubernetes-mastery
|
+-- PostgreSQL
Port: 5432

```
The frontend and backend run outside Kubernetes during Phase 1.
PostgreSQL runs inside the Kubernetes development cluster.
## Repository
Project repository path:
```text
~/Kubernetes-Mastery
```
Primary Git branch:
```text
main
```
## Application Communication Flow
```text
React Application
|
| /api requests
v
Vite Development Proxy
|
| HTTP — 127.0.0.1:8000
v
FastAPI
|
| PostgreSQL — 127.0.0.1:15432
v
kubectl port-forward
|
v
Kubernetes API Server
|
v
Selected PostgreSQL Pod:5432
```
Vite forwards application API requests to FastAPI.
FastAPI accesses PostgreSQL through a local port-forward connection.
The PostgreSQL Service is used to select a backing Pod and resolve
the target port for the port-forward connection.
## Kubernetes Development Resources
```text
Kubernetes Cluster
|
+-- Namespace: kubernetes-mastery
| |
| +-- PostgreSQL Deployment
| +-- PostgreSQL ReplicaSet
| +-- PostgreSQL Pod
| +-- PostgreSQL Service
| +-- PostgreSQL Secret
| +-- PostgreSQL PVC
| |
| | Binding
| |
+-- PostgreSQL PV <+
```
The Deployment manages the ReplicaSet, which maintains the desired
PostgreSQL Pod.
The PersistentVolume is cluster-scoped.
The PersistentVolumeClaim is namespace-scoped.
## PostgreSQL Development Storage
| Configuration | Value |
|---|---|
| PersistentVolume | postgresql-pv |
| PersistentVolumeClaim | postgresql-pvc |
| Capacity | 5Gi |
| Access Mode | ReadWriteOnce |
| Reclaim Policy | Retain |
| Storage Type | hostPath |
| Storage Path | /var/lib/kubernetes-mastery/postgresql |
PostgreSQL uses persistent storage backed by the EC2 node's local
filesystem.
Data can survive Pod replacement on the same node, provided the
underlying storage remains available.
This storage configuration is intended for the single-node
development environment and is not production-grade database
storage.
## Application Configuration
Backend configuration is centralized in:
```text
backend/app/config.py
```
Environment-specific configuration is maintained in:
```text
backend/.env
```
The environment configuration template is maintained in:
```text
backend/.env.example
```
Frontend development and proxy configuration is maintained in:
```text
frontend/vite.config.js
```
The backend uses the following PostgreSQL connection address:
```dotenv
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=15432
```
Actual credentials must not be stored in this documentation.
The backend/.env file must not be committed to Git.
The backend/.env.example file must not contain actual credentials.
## Development Ports
| Component | Port |
|---|---|
| Vite Development Server | 5173 |
| FastAPI Development Server | 8000 |
| PostgreSQL Local Port-Forward | 15432 |
| PostgreSQL Service | 5432 |
## Development Workflow
### Verify Kubernetes
```bash
kubectl config current-context
kubectl get nodes
kubectl get namespace kubernetes-mastery
kubectl get deployment,pods,service,pvc -n kubernetes-mastery
```
Confirm that the current context corresponds to the intended
development cluster.
### Start PostgreSQL Port-Forward
Terminal 1 — EC2 Amazon Linux:
```bash
kubectl port-forward \
-n kubernetes-mastery \
service/postgresql 15432:5432
```
Keep this terminal running.
### Start FastAPI
Terminal 2 — EC2 Amazon Linux:
```bash
cd ~/Kubernetes-Mastery/backend
source .venv/bin/activate
uvicorn app.main:app --host 127.0.0.1 --port 8000
```
Keep this terminal running.
### Start React + Vite
Terminal 3 — EC2 Amazon Linux:
```bash
cd ~/Kubernetes-Mastery/frontend
npm run dev
```
Keep this terminal running.
Use the URL displayed by Vite.
When accessing the application from a local browser through
VS Code Remote SSH, forward the Vite development port using
the Ports tab.
### Verify Backend Connectivity
Terminal 4 — EC2 Amazon Linux:
```bash
curl --fail-with-body http://127.0.0.1:8000/health
curl --fail-with-body http://127.0.0.1:8000/health/database
```
Expected application health response:
```json
{"status":"healthy"}
```
Expected database health response:
```json
{"status":"healthy","database":"connected"}
```
### Review Git Changes
```bash
cd ~/Kubernetes-Mastery
git status
git diff
```
Stage, review, commit and push only the intended project changes.
## Kubernetes CLI Safety
Kubernetes resources are managed using kubectl.
Always verify the current context before performing important
Kubernetes operations.
Explicitly specify the kubernetes-mastery namespace when
operating on namespace-scoped application resources.
## Development Environment Limitations
- Frontend and backend run directly on EC2.
- PostgreSQL runs inside the Kubernetes development cluster.
- PostgreSQL connectivity uses kubectl port-forward.
- PostgreSQL storage uses node-local hostPath storage.
- The current environment is intended for development.
- Development ports do not need to be exposed publicly.
## Phase 1 Outcome
Phase 1 establishes the application architecture, development
workflow, PostgreSQL environment and Kubernetes foundation.
Subsequent phases progressively introduce application
containerization, Kubernetes workloads, networking, configuration,
deployment automation and production infrastructure.

