# Comprehensive Troubleshooting Guide

## HAProxy Troubleshooting

### 1. HAProxy Won't Start

#### Check Configuration Syntax
```bash
# Test configuration file
haproxy -c -f /etc/haproxy/haproxy.cfg

# For Docker
docker exec haproxy haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg
```

#### Common Configuration Errors
```bash
# Check for missing files
ls -la /etc/ssl/certs/example.com.pem  # SSL certificate
ls -la /etc/haproxy/errors/           # Error pages

# Verify bind addresses
netstat -tulpn | grep :80
netstat -tulpn | grep :443
netstat -tulpn | grep :8404
```

#### Fix Permissions Issues
```bash
# HAProxy user permissions
sudo chown -R haproxy:haproxy /var/lib/haproxy/
sudo chown haproxy:haproxy /run/haproxy/

# Certificate permissions
sudo chown haproxy:haproxy /etc/ssl/certs/example.com.pem
sudo chmod 600 /etc/ssl/certs/example.com.pem
```

### 2. HAProxy Running But Not Accessible

#### Check Service Status
```bash
# Native installation
sudo systemctl status haproxy
sudo journalctl -u haproxy -f

# Docker installation
docker ps | grep haproxy
docker logs haproxy -f
```

#### Network Connectivity Issues
```bash
# Test local binding
curl -v http://localhost:80
curl -v http://localhost:8404/stats

# Test from remote machine
curl -v http://HAPROXY_IP:80
nc -zv HAPROXY_IP 80

# Check firewall rules
sudo ufw status
sudo iptables -L -n | grep -E "(80|443|8404)"
```

### 3. Backend Servers Showing as DOWN

#### Check Backend Connectivity
```bash
# Test direct connection to Kubernetes nodes
curl -H "Host: whoami.example.com" http://192.168.150.140:30080
curl -H "Host: whoami.example.com" http://192.168.150.141:30080
curl -H "Host: whoami.example.com" http://192.168.150.142:30080

# Check NodePort service status
kubectl get svc traefik-external -n traefik-system
```

#### Health Check Issues
```bash
# View HAProxy logs for health check failures
sudo tail -f /var/log/haproxy.log | grep -i "health"

# Check if Traefik responds to health checks
curl http://192.168.150.140:30080/ping
curl http://192.168.150.141:30080/ping
curl http://192.168.150.142:30080/ping
```

#### Fix Health Check Configuration
```bash
# Modify haproxy.cfg health check if needed
# Replace /ping with /healthz or remove health check temporarily
option httpchk GET /
http-check expect status 200-399
```

### 4. SSL/TLS Issues

#### Certificate Problems
```bash
# Verify certificate format
openssl x509 -in /etc/ssl/certs/example.com.crt -text -noout

# Check combined certificate file
openssl x509 -in /etc/ssl/certs/example.com.pem -text -noout
openssl rsa -in /etc/ssl/certs/example.com.pem -check
```

#### SSL Handshake Failures
```bash
# Test SSL connection
openssl s_client -connect HAPROXY_IP:443 -servername example.com

# Check SSL logs
sudo tail -f /var/log/haproxy.log | grep -i ssl
```

## Traefik Troubleshooting

### 1. Traefik Pod Issues

#### Check Traefik Status
```bash
# Find Traefik namespace
kubectl get pods --all-namespaces | grep traefik

# Check pod status
kubectl get pods -n traefik-system
kubectl describe pod -n traefik-system traefik-xxxx

# Check logs
kubectl logs -n traefik-system deployment/traefik -f
```

#### Traefik Configuration Issues
```bash
# Check Traefik configuration
kubectl get configmap -n traefik-system
kubectl describe configmap traefik-config -n traefik-system

# Check CRDs
kubectl get crd | grep traefik
kubectl get ingressroute --all-namespaces
```

### 2. Service Discovery Problems

#### Check Ingress Resources
```bash
# List all ingress resources
kubectl get ingress --all-namespaces
kubectl get ingressroute --all-namespaces

# Describe specific ingress
kubectl describe ingress whoami-ingress
kubectl describe ingressroute whoami-ingressroute
```

#### Service Resolution Issues
```bash
# Check service exists and has endpoints
kubectl get svc whoami-service
kubectl get endpoints whoami-service

# Test service resolution from within cluster
kubectl run debug --image=busybox --rm -it --restart=Never -- nslookup whoami-service.default.svc.cluster.local
```

#### Check RBAC Permissions
```bash
# Check Traefik service account permissions
kubectl get clusterrole traefik
kubectl get clusterrolebinding traefik
kubectl describe clusterrole traefik
```

### 3. Traefik NodePort Service Issues

#### Verify NodePort Service
```bash
# Check service type and ports
kubectl get svc traefik-external -n traefik-system -o yaml

# Test NodePort on each node
curl -v http://192.168.150.140:30080
curl -v http://192.168.150.141:30080  
curl -v http://192.168.150.142:30080
```

#### Fix Service Selector Issues
```bash
# Check if service selector matches pod labels
kubectl get pods -n traefik-system --show-labels
kubectl get svc traefik-external -n traefik-system -o yaml | grep -A 5 selector

# List endpoints to verify pod matching
kubectl get endpoints traefik-external -n traefik-system
```

### 4. Ingress Routing Issues

#### Check Ingress Class
```bash
# Verify ingress class configuration
kubectl get ingressclass
kubectl describe ingressclass traefik

# Check if ingress has correct class specified
kubectl get ingress whoami-ingress -o yaml | grep -i class
```

#### Host Header Matching
```bash
# Test with specific host header
curl -H "Host: whoami.example.com" http://192.168.150.140:30080 -v

# Check Traefik logs for routing decisions
kubectl logs -n traefik-system deployment/traefik | grep -i "whoami"
```

## Kubernetes Troubleshooting

### 1. Application Pod Issues

#### Check Pod Status
```bash
# List all pods
kubectl get pods -o wide

# Check specific pod details
kubectl describe pod whoami-app-xxxx
kubectl logs whoami-app-xxxx

# Check resource usage
kubectl top pods
```

#### Pod Startup Issues
```bash
# Check events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check resource limits
kubectl describe pod whoami-app-xxxx | grep -A 10 "Limits"

# Check image pull issues
kubectl describe pod whoami-app-xxxx | grep -A 5 "Events"
```

### 2. Service Issues

#### Service Discovery Problems
```bash
# Check service configuration
kubectl get svc whoami-service -o yaml

# Test service internally
kubectl run debug --image=busybox --rm -it --restart=Never -- wget -qO- http://whoami-service.default.svc.cluster.local

# Check DNS resolution
kubectl run debug --image=busybox --rm -it --restart=Never -- nslookup whoami-service.default.svc.cluster.local
```

#### Endpoint Issues
```bash
# Check if service has endpoints
kubectl get endpoints whoami-service

# Compare with pod IPs
kubectl get pods -o wide | grep whoami

# Check pod labels match service selector
kubectl get pods --show-labels | grep whoami
kubectl get svc whoami-service -o yaml | grep -A 5 selector
```

### 3. Network Issues

#### Check Network Policies
```bash
# List network policies
kubectl get networkpolicy --all-namespaces

# Check if policies are blocking traffic
kubectl describe networkpolicy -n default
```

#### CNI Issues
```bash
# Check CNI plugin status
kubectl get pods -n kube-system | grep -E "(flannel|calico|weave)"

# Check node networking
kubectl get nodes -o wide
```

## General Debugging Commands

### 1. Comprehensive Status Check

```bash
#!/bin/bash
echo "=== HAProxy Status ==="
systemctl status haproxy 2>/dev/null || docker ps | grep haproxy

echo -e "\n=== HAProxy Stats ==="
curl -s http://localhost:8404/stats | grep -A 5 "kubernetes_traefik" || echo "Stats not accessible"

echo -e "\n=== Kubernetes Nodes ==="
kubectl get nodes

echo -e "\n=== Traefik Status ==="
kubectl get pods -n traefik-system

echo -e "\n=== Application Status ==="
kubectl get pods,svc,ingress | grep -E "(whoami|nginx-sample)"

echo -e "\n=== NodePort Services ==="
kubectl get svc --all-namespaces | grep NodePort

echo -e "\n=== Recent Events ==="
kubectl get events --sort-by=.metadata.creationTimestamp | tail -10
```

### 2. Network Connectivity Test

```bash
#!/bin/bash
NODES=("192.168.150.140" "192.168.150.141" "192.168.150.142")
NODEPORT="30080"

for node in "${NODES[@]}"; do
    echo "Testing node $node:$NODEPORT"
    curl -s -H "Host: whoami.example.com" "http://$node:$NODEPORT" | head -5 || echo "Failed to connect to $node"
    echo "---"
done
```

### 3. Complete Log Collection

```bash
#!/bin/bash
mkdir -p /tmp/debug-logs
cd /tmp/debug-logs

echo "Collecting logs..."

# HAProxy logs
if systemctl is-active haproxy >/dev/null 2>&1; then
    journalctl -u haproxy --no-pager > haproxy-systemd.log
elif docker ps | grep -q haproxy; then
    docker logs haproxy > haproxy-docker.log 2>&1
fi

# Kubernetes logs
kubectl get all --all-namespaces > k8s-resources.log
kubectl get events --all-namespaces --sort-by=.metadata.creationTimestamp > k8s-events.log
kubectl logs -n traefik-system deployment/traefik --tail=100 > traefik.log 2>&1
kubectl logs -l app=whoami --tail=50 > whoami.log 2>&1

# Network info
kubectl get svc --all-namespaces > services.log
kubectl get endpoints --all-namespaces > endpoints.log
kubectl get ingress --all-namespaces > ingress.log

echo "Logs collected in /tmp/debug-logs/"
ls -la /tmp/debug-logs/
```

## Common Issue Resolutions

### Issue: "502 Bad Gateway" from HAProxy

**Diagnosis:**
```bash
# Check backend health
curl -s http://your-haproxy-ip:8404/stats | grep kubernetes_traefik

# Test direct backend access
curl -H "Host: whoami.example.com" http://192.168.150.140:30080
```

**Solutions:**
1. Verify Traefik NodePort service is running
2. Check firewall rules on Kubernetes nodes
3. Verify Traefik is receiving and processing requests

### Issue: "404 Not Found" from Traefik

**Diagnosis:**
```bash
# Check ingress rules
kubectl get ingress whoami-ingress -o yaml

# Check host header
curl -H "Host: whoami.example.com" http://192.168.150.140:30080 -v
```

**Solutions:**
1. Verify ingress host matches request host header
2. Check ingress class is correct
3. Ensure service exists and has endpoints

### Issue: "Connection Refused"

**Diagnosis:**
```bash
# Check if service is listening
nc -zv your-haproxy-ip 80
nc -zv 192.168.150.140 30080

# Check process binding
netstat -tulpn | grep :80
```

**Solutions:**
1. Verify service is running and bound to correct interface
2. Check firewall rules
3. Verify port configuration

### Issue: Load Balancing Not Working

**Diagnosis:**
```bash
# Test multiple requests
for i in {1..10}; do curl -s http://whoami.example.com/ | grep Hostname; done
```

**Solutions:**
1. Check if multiple pods are running and ready
2. Verify service endpoints include all pods
3. Check HAProxy load balancing configuration

## Emergency Recovery Procedures

### 1. Quick Service Restoration

```bash
# Restart all components
sudo systemctl restart haproxy
kubectl rollout restart deployment/traefik -n traefik-system
kubectl rollout restart deployment/whoami-app
```

### 2. Bypass HAProxy for Testing

```bash
# Test direct access to Traefik
# Add to /etc/hosts:
192.168.150.140 whoami.example.com

# Test direct access
curl http://whoami.example.com:30080
```

### 3. Emergency Configuration Reset

```bash
# Reset to basic HAProxy config
sudo cp haproxy-backup.cfg /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy

# Reset Traefik service to LoadBalancer temporarily
kubectl patch svc traefik -n traefik-system -p '{"spec":{"type":"LoadBalancer"}}'
```

This troubleshooting guide should help you identify and resolve most common issues in your HAProxy + Traefik + Kubernetes setup. Always check logs first, then work through the network path from client to application systematically.