# NeuralForge Docker Setup Guide

**Production-Ready Docker Configuration for NeuralForge**

## Overview

This guide provides complete instructions for building and running NeuralForge as a standalone Docker application with no external dependencies beyond what's configured here.

---

## Quick Start

### 1. Build the Docker Image

```bash
cd /path/to/NeuralForge
docker build -t neuralforge:latest -f docker/Dockerfile .
```

### 2. Create `.env.local` (Never commit this)

```bash
cat > docker/.env.local << 'EOF'
# Server Configuration
SERVER_PORT=3001
NODE_ENV=production

# JWT Configuration
JWT_SECRET="generate-a-secure-random-string-at-least-32-characters-long"
SIG_KEY="generate-another-secure-random-string"
SIG_SALT="generate-third-secure-random-string"

# Email Configuration (SendGrid)
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=SG.your_actual_sendgrid_key_here
EMAIL_FROM=noreply@yourdomain.com
EMAIL_FROM_NAME=NeuralForge

# LLM Provider (Choose one)
LLM_PROVIDER=openai
OPEN_AI_KEY=sk-your-openai-key-here
OPEN_MODEL_PREF=gpt-4-turbo

# Vector Database
VECTOR_DB=lancedb

# Storage
STORAGE_DIR=/app/server/storage
EOF
```

### 3. Run the Docker Container

```bash
docker run -d \
  --name neuralforge \
  -p 3001:3001 \
  -v neuralforge-storage:/app/server/storage \
  --env-file docker/.env.local \
  neuralforge:latest
```

### 4. Access the Application

```
Frontend: http://localhost:3001
API Docs: http://localhost:3001/api/docs
Health Check: curl http://localhost:3001/api/health
```

---

## Docker Compose (Recommended for Production)

### Create `docker-compose.prod.yml`

```yaml
version: '3.8'

services:
  neuralforge:
    image: neuralforge:latest
    container_name: neuralforge-api
    ports:
      - "3001:3001"
    environment:
      NODE_ENV: production
      SERVER_PORT: 3001
      JWT_SECRET: ${JWT_SECRET}
      SIG_KEY: ${SIG_KEY}
      SIG_SALT: ${SIG_SALT}
      EMAIL_PROVIDER: ${EMAIL_PROVIDER}
      SENDGRID_API_KEY: ${SENDGRID_API_KEY}
      EMAIL_FROM: ${EMAIL_FROM}
      EMAIL_FROM_NAME: ${EMAIL_FROM_NAME}
      LLM_PROVIDER: ${LLM_PROVIDER}
      OPEN_AI_KEY: ${OPEN_AI_KEY}
      OPEN_MODEL_PREF: ${OPEN_MODEL_PREF}
      VECTOR_DB: ${VECTOR_DB}
      STORAGE_DIR: /app/server/storage
    volumes:
      - neuralforge-storage:/app/server/storage
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3001/api/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    networks:
      - neuralforge-network

  postgres:
    image: postgres:14-alpine
    container_name: neuralforge-postgres
    environment:
      POSTGRES_DB: neuralforge
      POSTGRES_USER: neuralforge_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped
    networks:
      - neuralforge-network

  redis:
    image: redis:7-alpine
    container_name: neuralforge-redis
    ports:
      - "6379:6379"
    restart: unless-stopped
    networks:
      - neuralforge-network

volumes:
  neuralforge-storage:
  postgres-data:

networks:
  neuralforge-network:
    driver: bridge
```

### Run with Docker Compose

```bash
# Create .env file for Docker Compose
cat > docker/.env.prod << 'EOF'
JWT_SECRET=your-secure-jwt-secret-here
SIG_KEY=your-secure-sig-key-here
SIG_SALT=your-secure-sig-salt-here
EMAIL_PROVIDER=sendgrid
SENDGRID_API_KEY=SG.your_sendgrid_key
EMAIL_FROM=noreply@yourdomain.com
EMAIL_FROM_NAME=NeuralForge
LLM_PROVIDER=openai
OPEN_AI_KEY=sk-your-key
OPEN_MODEL_PREF=gpt-4-turbo
DB_PASSWORD=your-secure-postgres-password
EOF

# Start services
docker-compose -f docker-compose.prod.yml --env-file docker/.env.prod up -d
```

---

## Security Best Practices

### 1. Environment Variables (CRITICAL)

**NEVER commit `.env` or `.env.prod` files!**

They are automatically excluded in `.gitignore`. Always use:
- `docker/.env.local` for local development
- `docker/.env.prod` for production (stored in secure vault)
- Kubernetes Secrets or Docker Secrets for production

### 2. Secrets Rotation

```bash
# Generate secure secrets
openssl rand -base64 32  # JWT_SECRET
openssl rand -base64 32  # SIG_KEY
openssl rand -base64 32  # SIG_SALT

# Update in production vault and restart container
docker restart neuralforge
```

### 3. Network Security

```yaml
# docker-compose.prod.yml - Production setup
networks:
  neuralforge-network:
    driver: bridge
    driver_opts:
      com.docker.network.bridge.name: br-neuralforge

services:
  neuralforge:
    networks:
      - neuralforge-network
    # Only expose via reverse proxy (nginx/traefik), not public port
```

### 4. Volume Security

```bash
# Ensure proper permissions
docker exec neuralforge chown -R 1000:1000 /app/server/storage
docker exec neuralforge chmod -R 750 /app/server/storage
```

---

## Dockerfile Reference

### Key Sections

```dockerfile
# Multi-stage build for optimization
FROM node:18-alpine as dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production image (minimal size)
FROM node:18-alpine
WORKDIR /app
COPY --from=dependencies /app/node_modules ./node_modules
COPY . .
EXPOSE 3001
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s CMD node healthcheck.js
CMD ["npm", "start"]
```

### Build Arguments

```bash
# Custom registry
docker build \
  --build-arg REGISTRY=gcr.io/my-project \
  --build-arg NODE_VERSION=18 \
  -t neuralforge:latest \
  -f docker/Dockerfile .
```

---

## Monitoring & Logging

### 1. View Logs

```bash
# Real-time logs
docker logs -f neuralforge

# Last 100 lines
docker logs --tail 100 neuralforge

# With timestamps
docker logs -f --timestamps neuralforge
```

### 2. Health Checks

```bash
# Manual health check
curl -s http://localhost:3001/api/health | jq .

# Docker inspect health status
docker inspect --format='{{.State.Health.Status}}' neuralforge

# Detailed health info
docker inspect neuralforge | jq '.[] | .State.Health'
```

### 3. Performance Monitoring

```bash
# CPU and memory usage
docker stats neuralforge

# Full container metrics
docker inspect neuralforge | jq '.[] | {Memory: .HostConfig.Memory, CPUs: .HostConfig.CpuQuotas}'
```

---

## Troubleshooting

### Issue: "Port 3001 already in use"

```bash
# Find process using port
lsof -i :3001

# Stop conflicting container
docker stop $(docker ps -q --filter "ancestor=neuralforge")

# Use different port
docker run -p 3002:3001 neuralforge:latest
```

### Issue: "Secret detected" GitHub warning

**Root Cause:** `.env` files committed to git  
**Solution:**

```bash
# Remove from git history
git rm --cached docker/.env
git commit -m "Remove .env from tracking"

# Regenerate secrets
openssl rand -base64 32 | tr -d '\n' | xclip  # Copy to clipboard

# Update in secure vault, not in repo
```

### Issue: Container exits immediately

```bash
# Check logs
docker logs neuralforge

# Common causes:
# 1. Missing environment variables
# 2. Database connection failed
# 3. Invalid API keys

# Debug with bash access
docker run -it neuralforge:latest /bin/sh
```

### Issue: LanceDB connection errors

```bash
# Ensure storage volume is mounted
docker inspect neuralforge | grep -A 10 Mounts

# Verify permissions
docker exec neuralforge ls -la /app/server/storage

# Recreate volume if needed
docker volume rm neuralforge-storage
docker volume create neuralforge-storage
```

---

## Production Deployment Checklist

- [ ] Generated secure JWT, SIG_KEY, SIG_SALT secrets
- [ ] Configured valid SendGrid API key
- [ ] Set LLM provider credentials
- [ ] Database password changed from default
- [ ] PostgreSQL password stored in vault
- [ ] SSL/TLS certificates configured
- [ ] Reverse proxy (nginx/traefik) set up
- [ ] Health checks passing
- [ ] Logging aggregation configured
- [ ] Monitoring/alerting enabled
- [ ] Backup strategy in place
- [ ] Rate limiting configured
- [ ] CORS settings verified

---

## Scaling with Kubernetes

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: neuralforge
spec:
  replicas: 3
  selector:
    matchLabels:
      app: neuralforge
  template:
    metadata:
      labels:
        app: neuralforge
    spec:
      containers:
      - name: neuralforge
        image: neuralforge:latest
        ports:
        - containerPort: 3001
        env:
        - name: NODE_ENV
          value: production
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: neuralforge-secrets
              key: jwt-secret
        - name: SENDGRID_API_KEY
          valueFrom:
            secretKeyRef:
              name: neuralforge-secrets
              key: sendgrid-key
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 3001
          initialDelaySeconds: 40
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /api/health
            port: 3001
          initialDelaySeconds: 10
          periodSeconds: 5
```

---

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build Docker image
        run: |
          docker build -t neuralforge:${{ github.sha }} \
            -f docker/Dockerfile .
      
      - name: Push to registry
        run: |
          docker login -u ${{ secrets.DOCKER_USER }} -p ${{ secrets.DOCKER_PASS }}
          docker push neuralforge:${{ github.sha }}
```

---

## Support & Documentation

- **API Documentation:** http://localhost:3001/api/docs
- **GitHub:** https://github.com/pradnish18/NeuralForge
- **Issues:** https://github.com/pradnish18/NeuralForge/issues
- **Discussions:** https://github.com/pradnish18/NeuralForge/discussions

---

**Last Updated:** 2024  
**Maintained By:** Pradnish Chintada  
**License:** MIT
