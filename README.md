# Docker Containerization Assignment

This repository contains two containerized projects demonstrating Docker implementation.

## Projects

### 1. Next.js Docker (`nextjs-docker`)
A Next.js application containerized with Docker.

**Technologies:**
- Next.js
- Node.js 22 Alpine
- Docker

**How to Run:**
```bash
cd nextjs-docker
docker build -t nextjs-docker .
docker run -p 3001:3000 nextjs-docker
```
Access at: http://localhost:3001

---

### 2. FastAPI Docker (`fastapi-docker`)
A FastAPI application containerized with Docker.

**Technologies:**
- FastAPI
- Python 3.12
- UV package manager
- Docker

**How to Run:**
```bash
cd fastapi-docker
docker build -t fastapi-docker .
docker run -p 8001:8000 fastapi-docker
```
Access at: http://localhost:8001

API Documentation: http://localhost:8001/docs

---

## Docker Screenshots

### Docker Images
![Next.js Images](screenshots/next-js-container.png) 
![Fastapi Images](screenshots/fastapi-container.png) 


### Docker Containers Running
![Next.js Container](screenshots/next-js.png)
![Fastapi Container](screenshots/fastapi.png) 
---

## Project Structure
```
docker-assignment/
├── nextjs-docker/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── (Next.js project files)
├── fastapi-docker/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── main.py
│   └── (FastAPI project files)
├── screenshots/
│   ├── docker-images.png
│   └── docker-containers.png
└── README.md
```

---

## Assignment Details

**Class:** 13  
**Date:** January 04, 2026  
**Topic:** Docker Containerization

---

## Author
[Kinza Saeed]