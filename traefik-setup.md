# Traefik Configuration for External Access

## Overview

To allow HAProxy to reach Traefik inside the Kubernetes cluster, we need to expose Traefik via a NodePort service. This makes Traefik accessible on a specific port on all Kubernetes nodes.

## Service Configuration Options

### Option 1: Create New NodePort Service (Recommended)

Apply the `traefik-nodeport-service.yaml` file:

```bash
kubectl apply -f traefik-nodeport-service.yaml
```

This creates a new service that exposes Traefik on:
- Port 30080 (HTTP) on all nodes
- Port 30443 (HTTPS) on all nodes

### Option 2: Modify Existing Traefik Service

If you prefer to modify your existing Traefik service:

```bash
# Check current Traefik service
kubectl get svc -n traefik-system

# Patch existing service to NodePort
kubectl patch svc traefik -n traefik-system -p '{
  "spec": {
    "type": "NodePort",
    "ports": [
      {
        "name": "web",
        "port": 80,
        "targetPort": 80,
        "nodePort": 30080,
        "protocol": "TCP"
      },
      {
        "name": "websecure", 
        "port": 443,
        "targetPort": 443,
        "nodePort": 30443,
        "protocol": "TCP"
      }
    ]
  }
}'
```

## Verification

After applying the configuration, verify the service:

```bash
# Check the service
kubectl get svc -n traefik-system

# Verify NodePort accessibility from any node
curl -H "Host: traefik.example.com" http://192.168.150.140:30080
curl -H "Host: traefik.example.com" http://192.168.150.141:30080
curl -H "Host: traefik.example.com" http://192.168.150.142:30080
```

## Important Notes

1. **Namespace**: Adjust the namespace in the YAML file to match where Traefik is installed (common namespaces: `traefik-system`, `kube-system`, `traefik`)

2. **NodePort Range**: NodePorts must be in the range 30000-32767. The example uses 30080 and 30443.

3. **Selector Labels**: Ensure the selector labels match your Traefik deployment. Common labels include:
   - `app.kubernetes.io/name: traefik`
   - `app: traefik`
   - `k8s-app: traefik`

4. **Firewall**: Ensure your nodes' firewalls allow traffic on the NodePort ports (30080, 30443).

## Finding Your Traefik Deployment

To find the correct labels for your Traefik deployment:

```bash
# Find Traefik namespace
kubectl get pods --all-namespaces | grep traefik

# Check Traefik deployment labels
kubectl get deployment traefik -n traefik-system -o yaml | grep -A 10 "labels:"

# Check existing service
kubectl get svc traefik -n traefik-system -o yaml
```