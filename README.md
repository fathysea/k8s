# HAProxy + Traefik Kubernetes Setup

This guide explains how to set up HAProxy as an external load balancer in front of a Kubernetes cluster with Traefik as the ingress controller.

## Architecture Overview

### Traffic Flow

```
Client Request
    ↓
HAProxy (External - Port 80/443)
    ↓
Traefik Service (NodePort on all K8s nodes)
    ↓
Traefik Ingress Controller (Inside K8s cluster)
    ↓
Kubernetes Service (ClusterIP)
    ↓
Application Pod(s)
```

### Detailed Traffic Flow Explanation

1. **Client Request**: A client sends an HTTP/HTTPS request to your domain (e.g., `app.example.com`)

2. **HAProxy Reception**: 
   - HAProxy receives the request on port 80 (HTTP) or 443 (HTTPS)
   - If HTTPS, HAProxy can terminate SSL/TLS or pass it through
   - HAProxy examines the Host header to determine routing

3. **Load Balancing to Kubernetes Nodes**:
   - HAProxy forwards the request to one of your Kubernetes nodes (master, worker1, or worker2)
   - The request goes to the Traefik NodePort service (typically port 30000-32767 range)
   - HAProxy adds important headers: X-Forwarded-For, X-Forwarded-Proto, Host

4. **Traefik Processing**:
   - Traefik receives the request on its NodePort
   - Traefik examines the Host header and path to match against Ingress rules
   - Traefik performs service discovery by watching Kubernetes Ingress resources
   - Based on the match, Traefik forwards to the appropriate Kubernetes Service

5. **Kubernetes Service Routing**:
   - The Kubernetes Service (ClusterIP) receives the request
   - Service performs load balancing across healthy Pod endpoints
   - Request is forwarded to one of the application Pods

6. **Application Response**:
   - Application Pod processes the request and sends response back
   - Response flows back through the same path: Pod → Service → Traefik → HAProxy → Client

### Key Benefits of This Architecture

- **High Availability**: HAProxy can distribute traffic across all Kubernetes nodes
- **SSL Termination**: HAProxy can handle SSL/TLS termination outside the cluster
- **Advanced Load Balancing**: HAProxy provides sophisticated load balancing algorithms
- **Observability**: Centralized logging and monitoring at the HAProxy level
- **Security**: Additional security layer outside the Kubernetes cluster

## Components

- **HAProxy**: External load balancer (runs outside Kubernetes)
- **Traefik**: Ingress controller (runs inside Kubernetes)
- **Kubernetes Services**: Abstract layer for Pod access
- **Application Pods**: Your actual applications
