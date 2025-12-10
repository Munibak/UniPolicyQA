# Docker Setup and Usage Guide for UniPolicyQA

## Overview
This guide explains how to use Docker containerization for the UniPolicyQA project, fulfilling the project requirement for Dockerfile and Docker Compose configuration.

---

## 1. Prerequisites

### Install Docker Desktop for Windows

1. **Download:**
   - Visit: https://www.docker.com/products/docker-desktop/
   - Click "Download for Windows"

2. **Install:**
   - Run `Docker Desktop Installer.exe`
   - Enable WSL 2 when prompted
   - Accept default settings
   - Restart your computer

3. **Verify Installation:**
   ```powershell
   docker --version
   docker-compose --version
   ```

4. **Start Docker Desktop:**
   - Launch Docker Desktop from Start Menu
   - Wait for green icon in system tray (Docker is running)

---

## 2. Project Docker Architecture

### Files Overview

#### **Dockerfile** (Backend Container)
- **Base Image:** Python 3.10-slim
- **System Dependencies:** Tesseract OCR for document processing
- **Python Dependencies:** All packages from `requirements.txt`
- **Port:** Exposes 8000 for FastAPI backend
- **Data Persistence:** Mounts `./data` directory

#### **docker-compose.yml** (Multi-Container Orchestration)
- **Backend Service:** Python FastAPI application
- **Frontend Service:** Node.js React + Vite application
- **Networking:** Both containers on same network
- **Volumes:** Persistent storage for uploads, ChromaDB, and logs

#### **.dockerignore** (Build Optimization)
- Excludes unnecessary files from Docker image
- Reduces build time and image size
- Prevents virtual environments and node_modules from being copied

---

## 3. How to Use Docker with Your Project

### Option A: Full Stack with Docker Compose (Recommended)

This runs both backend and frontend in containers.

```powershell
# Navigate to project directory
cd C:\Users\munib\Desktop\nlp_proj

# Build and start all services
docker-compose up --build

# Services will be available at:
# - Frontend: http://localhost:5173
# - Backend API: http://localhost:8000
# - API Docs: http://localhost:8000/docs
```

**What happens:**
1. Builds backend Docker image (installs Python, Tesseract, dependencies)
2. Starts backend container on port 8000
3. Starts frontend container on port 5173
4. Mounts data volumes for persistence
5. Loads environment variables from `.env`

**To stop:**
```powershell
# Stop containers (Ctrl+C in terminal, then)
docker-compose down

# Stop and remove all volumes (clean slate)
docker-compose down -v
```

### Option B: Backend Container Only

Run backend in Docker, frontend directly:

```powershell
# Build backend image
docker build -t unipolicyqa-backend .

# Run backend container
docker run -p 8000:8000 -v "%cd%\data:/app/data" -v "%cd%\.env:/app/.env" unipolicyqa-backend

# In another terminal: Run frontend directly
cd frontend
npm run dev
```

### Option C: Development Mode (No Docker)

For active development with faster iteration:

```powershell
# Terminal 1: Backend
python main.py

# Terminal 2: Frontend
cd frontend
npm run dev
```

---

## 4. Docker Commands Reference

### Basic Operations

```powershell
# Start services (build if needed)
docker-compose up --build

# Start in background (detached mode)
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs

# View logs for specific service
docker-compose logs backend
docker-compose logs frontend

# Restart services
docker-compose restart

# Rebuild without cache (clean build)
docker-compose build --no-cache
```

### Container Management

```powershell
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop a specific container
docker stop <container-id>

# Remove a container
docker rm <container-id>

# Execute command in running container
docker exec -it <container-id> bash
```

### Image Management

```powershell
# List Docker images
docker images

# Remove an image
docker rmi <image-id>

# Remove all unused images
docker image prune -a
```

### Volume Management

```powershell
# List volumes
docker volume ls

# Remove unused volumes
docker volume prune

# Inspect volume
docker volume inspect <volume-name>
```

---

## 5. How Docker Works in Your Project

### Backend Container (FastAPI + All Agents)

**Build Process:**
1. Starts from Python 3.10 slim image
2. Installs system packages (Tesseract OCR)
3. Copies `requirements.txt`
4. Installs Python dependencies:
   - google-generativeai (Gemini API)
   - sentence-transformers (Hugging Face)
   - chromadb (Vector database)
   - langchain-text-splitters (Text chunking)
   - PyMuPDF (PDF processing)
   - FastAPI (Web framework)
5. Copies application code (all agents)
6. Creates data directories
7. Exposes port 8000
8. Runs `python main.py`

**Runtime:**
- All 9 agents run inside container
- Processes PDFs with OCR support
- Stores vectors in ChromaDB (persistent volume)
- Serves REST API on port 8000

### Frontend Container (React + Vite)

**Build Process:**
1. Uses Node.js 18 Alpine image
2. Mounts frontend directory
3. Runs `npm install` (installs dependencies)
4. Runs `npm run dev --host` (starts dev server)

**Runtime:**
- Hot-reload enabled (code changes reflect instantly)
- Serves UI on port 5173
- Connects to backend at `http://backend:8000`

### Data Persistence

**Mounted Volumes:**
```yaml
volumes:
  - ./data:/app/data          # Uploads, ChromaDB, logs
  - ./.env:/app/.env           # Environment variables
  - ./frontend:/app            # Frontend code (hot-reload)
```

**Benefits:**
- Data survives container restarts
- No data loss when updating code
- Easy backup (just copy `./data` folder)

---

## 6. Troubleshooting

### Docker Desktop Not Starting

**Issue:** Docker Engine fails to start
**Solution:**
1. Enable Virtualization in BIOS
2. Enable WSL 2: `wsl --install`
3. Restart computer
4. Update Docker Desktop to latest version

### Port Already in Use

**Issue:** `Error: port 8000 already allocated`
**Solution:**
```powershell
# Find process using port
netstat -ano | findstr :8000

# Kill the process (use PID from above)
taskkill /PID <process-id> /F

# Or change port in docker-compose.yml
ports:
  - "8001:8000"  # Use 8001 instead
```

### Build Fails - Missing Dependencies

**Issue:** `pip install` fails in Docker build
**Solution:**
```powershell
# Rebuild without cache
docker-compose build --no-cache

# Check requirements.txt for typos
cat requirements.txt
```

### Container Exits Immediately

**Issue:** Container starts then stops
**Solution:**
```powershell
# View logs to see error
docker-compose logs backend

# Common causes:
# - Missing .env file (create one with GOOGLE_API_KEY)
# - Port conflict (change port in docker-compose.yml)
# - Syntax error in code (check logs)
```

### ChromaDB Permission Errors

**Issue:** `PermissionError: [Errno 13] Permission denied: '/app/data/chroma_db'`
**Solution:**
```powershell
# Create data directory with proper permissions
mkdir data\chroma_db
mkdir data\uploads
mkdir data\logs

# Or run docker-compose with admin privileges
```

### Frontend Can't Connect to Backend

**Issue:** `Network Error` or `CORS` errors
**Solution:**
1. Check backend is running: `docker-compose logs backend`
2. Verify CORS settings in `config.py`
3. Update frontend API URL in `App.jsx`:
   ```javascript
   const API_BASE = 'http://localhost:8000'
   ```

---

## 7. Production Deployment

### For Submission/Presentation

```powershell
# Clean start
docker-compose down -v
docker-compose up --build

# Test the system
# 1. Upload a policy document
# 2. Ask a question
# 3. Verify all 9 agents working
# 4. Show citations and summary
```

### For Server Deployment

```powershell
# Build optimized production images
docker-compose -f docker-compose.prod.yml build

# Run in background
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

---

## 8. Benefits of Docker for Your Project

### ✅ Fulfills Project Requirements
- Dockerfile included (backend containerization)
- Docker Compose file included (multi-container orchestration)
- Production-ready deployment strategy

### ✅ Consistency Across Environments
- Same behavior on Windows, Mac, Linux
- No "works on my machine" issues
- Instructors can run your project easily

### ✅ Isolated Environment
- No conflicts with system Python/Node
- All dependencies bundled
- Tesseract OCR included (no separate install)

### ✅ Easy Setup for Demo
- One command to start everything: `docker-compose up`
- No need to install Python, Node, Tesseract manually
- Perfect for live presentation

### ✅ Data Persistence
- Uploaded documents persist across restarts
- ChromaDB vector database preserved
- Logs maintained for debugging

---

## 9. When to Use Docker vs Direct Execution

### Use Docker For:
- **Final submission** (required deliverable)
- **Live presentation** (one-command demo)
- **Testing deployment** (verify everything works in container)
- **Sharing with team** (consistent environment)

### Use Direct Execution For:
- **Active development** (faster code changes)
- **Debugging** (easier to see errors)
- **Testing individual agents** (quick iteration)

---

## 10. Docker Architecture Diagram

```
┌─────────────────────────────────────────────────────┐
│                  Docker Compose                      │
│                                                      │
│  ┌────────────────────┐    ┌─────────────────────┐ │
│  │  Frontend Container│    │  Backend Container  │ │
│  │                    │    │                     │ │
│  │  Node.js 18        │    │  Python 3.10        │ │
│  │  React + Vite      │    │  FastAPI            │ │
│  │  Port: 5173        │───▶│  Port: 8000         │ │
│  │                    │    │                     │ │
│  │  Hot-reload: Yes   │    │  9 Agents:          │ │
│  └────────────────────┘    │  - Ingestion        │ │
│                             │  - Chunker          │ │
│  ┌────────────────────┐    │  - Embedding        │ │
│  │  Volumes (Persist) │    │  - VectorDB         │ │
│  │                    │    │  - Retriever        │ │
│  │  ./data ◀─────────┼────│  - Answer Gen       │ │
│  │   ├─ uploads/      │    │  - Policy Checker   │ │
│  │   ├─ chroma_db/    │    │  - Query Proc       │ │
│  │   └─ logs/         │    │  - Response Format  │ │
│  │                    │    │                     │ │
│  │  ./.env ◀─────────┼────│  Tesseract OCR      │ │
│  │  (API Key)         │    │  ChromaDB           │ │
│  └────────────────────┘    └─────────────────────┘ │
│                                                      │
└─────────────────────────────────────────────────────┘
         ▲                              ▲
         │                              │
    localhost:5173              localhost:8000
    (User Interface)            (REST API)
```

---

## 11. Quick Reference

### Start Project
```powershell
docker-compose up --build
```

### Stop Project
```powershell
docker-compose down
```

### View Logs
```powershell
docker-compose logs -f
```

### Clean Restart
```powershell
docker-compose down -v
docker-compose up --build
```

### Access Services
- Frontend: http://localhost:5173
- Backend: http://localhost:8000
- API Docs: http://localhost:8000/docs

---

## Conclusion

Docker containerization provides a professional, reproducible deployment strategy for UniPolicyQA. It fulfills the project requirement for Dockerfile + Docker Compose and demonstrates production-ready software engineering practices.

For your final submission, include:
1. ✅ `Dockerfile` (backend)
2. ✅ `docker-compose.yml` (full stack)
3. ✅ `.dockerignore` (build optimization)
4. ✅ This documentation (DOCKER_GUIDE.md)
5. ✅ Working system demonstrable with `docker-compose up`
