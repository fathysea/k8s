# Sample Application Deployment and Configuration Guide

## Overview

This directory contains two sample applications to test your HAProxy + Traefik + Kubernetes setup:

1. **WhoAmI App**: Simple application that displays request information
2. **Nginx App**: Custom HTML page demonstrating the traffic flow

## Application 1: WhoAmI Application

### Files:
- `whoami-deployment.yaml`: Deployment with 3 replicas
- `whoami-service.yaml`: ClusterIP Service
- `whoami-ingress.yaml`: Standard Kubernetes Ingress
- `whoami-ingressroute.yaml`: Traefik IngressRoute (alternative)

### Deploy WhoAmI Application:

```bash
# Deploy all components
kubectl apply -f whoami-deployment.yaml
kubectl apply -f whoami-service.yaml

# Choose ONE of these ingress options:
# Option 1: Standard Kubernetes Ingress
kubectl apply -f whoami-ingress.yaml

# Option 2: Traefik IngressRoute (more features)
kubectl apply -f whoami-ingressroute.yaml
```

### Verify Deployment:

```bash
# Check deployment status
kubectl get deployments
kubectl get pods -l app=whoami
kubectl get services
kubectl get ingress  # or kubectl get ingressroute

# Check pod logs
kubectl logs -l app=whoami
```

## Application 2: Nginx Application

### Features:
- Custom HTML page showing the traffic flow
- ConfigMap for easy content updates
- Pod hostname and timestamp display

### Deploy Nginx Application:

```bash
# Deploy all components (includes ConfigMap, Deployment, Service, Ingress)
kubectl apply -f nginx-app.yaml
```

### Verify Deployment:

```bash
# Check all components
kubectl get all -l app=nginx-sample
kubectl get configmap nginx-html
kubectl get ingress nginx-ingress
```

## How Traefik Discovers and Routes Traffic

### 1. Service Discovery Process

Traefik automatically discovers services through:

1. **Ingress Resource Watching**: 
   - Traefik watches for Ingress resources across all namespaces
   - When an Ingress is created, Traefik reads the rules and creates routing configuration

2. **Label Selectors**:
   - Ingress references the Service by name
   - Service uses selectors to find matching Pods
   - Traefik resolves the Service endpoints (Pod IPs)

3. **Dynamic Configuration**:
   - Configuration updates happen automatically
   - No restart required when adding/removing services
   - Load balancing automatically includes healthy pods

### 2. Routing Decision Process

When a request arrives at Traefik:

1. **Host Header Matching**: Traefik examines the `Host` header
2. **Rule Evaluation**: Matches against Ingress rules (Host + Path)
3. **Service Lookup**: Finds the corresponding Kubernetes Service
4. **Endpoint Selection**: Chooses a healthy Pod endpoint
5. **Request Forwarding**: Forwards request to the selected Pod

### 3. Configuration Examples

#### Standard Ingress Approach:
```yaml
spec:
  rules:
  - host: whoami.example.com  # Traefik matches this host
    http:
      paths:
      - path: /               # Path matching (Prefix)
        pathType: Prefix
        backend:
          service:
            name: whoami-service  # Target service
            port:
              number: 80
```

#### Traefik IngressRoute Approach:
```yaml
spec:
  routes:
  - match: Host(`whoami.example.com`)  # More flexible matching
    kind: Rule
    services:
    - name: whoami-service
      port: 80
    middlewares:  # Additional processing
    - name: headers
```

### 4. Load Balancing

Traefik provides several load balancing methods:

- **Round Robin** (default): Requests distributed evenly
- **Weighted Round Robin**: Based on Pod readiness and resources
- **Health Checks**: Automatic exclusion of unhealthy Pods

## Testing Individual Components

### Test Service Discovery:

```bash
# Check if Traefik can see the services
kubectl logs -n traefik-system deployment/traefik | grep -i "service"

# Check Traefik dashboard (if enabled)
kubectl port-forward -n traefik-system deployment/traefik 8080:8080
# Visit http://localhost:8080/dashboard/
```

### Test Service Connectivity:

```bash
# Test service directly (from within cluster)
kubectl run debug --image=busybox --rm -it --restart=Never -- sh
wget -qO- http://whoami-service.default.svc.cluster.local
```

### Test Ingress Rules:

```bash
# Check Ingress status
kubectl describe ingress whoami-ingress

# Test with specific host header
curl -H "Host: whoami.example.com" http://192.168.150.140:30080
```

## Scaling and High Availability

### Scale Applications:

```bash
# Scale whoami application
kubectl scale deployment whoami-app --replicas=5

# Verify new pods are added to load balancing
kubectl get endpoints whoami-service
```

### Monitor Load Distribution:

```bash
# Watch pod logs to see request distribution
kubectl logs -f -l app=whoami

# Multiple requests to see load balancing
for i in {1..10}; do curl -H "Host: whoami.example.com" http://your-haproxy-ip/; done
```

## Common Configuration Issues

### 1. Ingress Class
Ensure your Ingress specifies the correct ingress class:
```yaml
spec:
  ingressClassName: traefik
```

### 2. Namespace Issues
Make sure all resources are in the same namespace or properly referenced:
```bash
kubectl get all -n default
```

### 3. DNS Resolution
Verify service names resolve correctly:
```bash
kubectl exec -it debug -- nslookup whoami-service.default.svc.cluster.local
```

### 4. Port Configuration
Ensure service ports match container ports:
```bash
kubectl describe service whoami-service
kubectl describe pod <pod-name>
```