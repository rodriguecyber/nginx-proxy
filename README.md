# Nginx Proxy Project

## Overview
A lightweight reverse proxy service built with Nginx running in a Docker container. This project demonstrates containerization of Nginx and its configuration for proxying requests to an upstream service.

## Project Structure
```
nginx-proxy/
├── Dockerfile          # Docker image definition
└── nginx.config        # Nginx configuration file
```

## Purpose
This project serves as a **reverse proxy** that:
- Listens on port 80
- Routes all incoming HTTP requests to `http://host.docker.internal:5000`
- Acts as an intermediary between clients and a backend service

## Key Components

### Dockerfile
- **Base Image**: `nginx:alpine` - Lightweight Nginx image based on Alpine Linux
- **Configuration**: Copies custom Nginx configuration file to `/etc/nginx/nginx.conf`
- **Size**: Minimal footprint for production deployments

### nginx.config
- **Event Model**: Bare `events {}` block for worker connection handling
- **HTTP Server**: Single server block listening on port 80
- **Proxy Pass**: Routes all requests to a backend service on the host machine (port 5000)

## Usage

### Build the Docker Image
```bash
docker build -t nginx-proxy .
```

### Run the Container
```bash
docker run -p 8080:80 nginx-proxy
```

### Test the Proxy
```bash
curl http://localhost:8080
#docker will forward the request to port 80 (where nginx is listening to)
# Requests will be forwarded to http://host.docker.internal:5000 by nginx now
```

## Notes
- The proxy uses `host.docker.internal` to access services running on the Docker host
- Port 80 (HTTP) is exposed for incoming traffic
- The configuration is minimal; additional directives can be added for features like logging, caching, etc.
