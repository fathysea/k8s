# Quick Setup Commands

## Quick Deployment Commands

### 1. Deploy Traefik NodePort Service
```bash
kubectl apply -f traefik-nodeport-service.yaml
```

### 2. Deploy Sample Applications
```bash
# Deploy WhoAmI app
kubectl apply -f sample-app/whoami-deployment.yaml
kubectl apply -f sample-app/whoami-service.yaml
kubectl apply -f sample-app/whoami-ingress.yaml

# Deploy Nginx app
kubectl apply -f sample-app/nginx-app.yaml
```

### 3. Start HAProxy
```bash
# Using Docker
docker run -d \
  --name haproxy \
  --restart unless-stopped \
  -p 80:80 -p 443:443 -p 8404:8404 \
  -v $(pwd)/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro \
  haproxy:2.8-alpine

# Or native installation
sudo cp haproxy.cfg /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy
```

### 4. Add to /etc/hosts
```bash
echo "YOUR_HAPROXY_IP whoami.example.com" | sudo tee -a /etc/hosts
echo "YOUR_HAPROXY_IP app.example.com" | sudo tee -a /etc/hosts
```

### 5. Test the Setup
```bash
curl http://whoami.example.com/
curl http://app.example.com/
```

## Verification Commands

```bash
# Check all components
kubectl get pods,svc,ingress
curl -s http://your-haproxy-ip:8404/stats | grep kubernetes_traefik
```