# Complete Testing Guide for HAProxy + Traefik + Kubernetes Setup

## Prerequisites

Before testing, ensure you have:
- HAProxy running and configured
- Traefik exposed via NodePort (port 30080/30443)
- Sample application deployed
- Access to a machine that can reach your HAProxy server

## Phase 1: Component Testing

### 1.1 Test Kubernetes Components

```bash
# Verify Traefik is running
kubectl get pods -n traefik-system
kubectl get svc -n traefik-system

# Verify sample application
kubectl get pods,svc,ingress -l app=whoami
kubectl get pods,svc,ingress -l app=nginx-sample

# Check application health
kubectl logs -l app=whoami --tail=10
kubectl logs -l app=nginx-sample --tail=10
```

### 1.2 Test Direct Pod Access

```bash
# Get pod IP and test directly
POD_IP=$(kubectl get pod -l app=whoami -o jsonpath='{.items[0].status.podIP}')
kubectl run debug --image=busybox --rm -it --restart=Never -- wget -qO- http://$POD_IP
```

### 1.3 Test Service Access

```bash
# Test service from within cluster
kubectl run debug --image=busybox --rm -it --restart=Never -- sh
# Inside the pod:
wget -qO- http://whoami-service.default.svc.cluster.local
wget -qO- http://nginx-service.default.svc.cluster.local
```

### 1.4 Test Traefik NodePort Direct Access

```bash
# Test Traefik NodePort from external machine
curl -H "Host: whoami.example.com" http://192.168.150.140:30080
curl -H "Host: whoami.example.com" http://192.168.150.141:30080
curl -H "Host: whoami.example.com" http://192.168.150.142:30080

# Test nginx app
curl -H "Host: app.example.com" http://192.168.150.140:30080
curl -H "Host: app.example.com" http://192.168.150.141:30080
curl -H "Host: app.example.com" http://192.168.150.142:30080
```

## Phase 2: HAProxy Testing

### 2.1 Test HAProxy Configuration

```bash
# Test HAProxy configuration syntax
haproxy -c -f /path/to/haproxy.cfg

# For Docker installation:
docker exec haproxy haproxy -c -f /usr/local/etc/haproxy/haproxy.cfg
```

### 2.2 Test HAProxy Stats

```bash
# Access HAProxy statistics page
curl http://your-haproxy-ip:8404/stats

# Or open in browser:
# http://your-haproxy-ip:8404/stats
```

### 2.3 Test HAProxy Backend Health

```bash
# Check backend server status via stats
curl -s http://your-haproxy-ip:8404/stats | grep -A 5 "kubernetes_traefik"

# Look for server status (UP/DOWN)
# Check response times and error counts
```

## Phase 3: End-to-End Testing

### 3.1 Setup /etc/hosts for Testing

Add entries to your `/etc/hosts` file:

```bash
# Edit /etc/hosts (replace with your HAProxy IP)
sudo nano /etc/hosts

# Add these lines:
YOUR_HAPROXY_IP whoami.example.com
YOUR_HAPROXY_IP app.example.com
YOUR_HAPROXY_IP api.example.com

# Example:
192.168.1.100 whoami.example.com
192.168.1.100 app.example.com
192.168.1.100 api.example.com
```

### 3.2 Test Complete Flow with curl

```bash
# Test WhoAmI application
curl -v http://whoami.example.com/

# Test Nginx application  
curl -v http://app.example.com/

# Test with specific headers
curl -H "X-Test-Header: mytest" http://whoami.example.com/

# Test HTTPS (if SSL termination configured)
curl -v https://whoami.example.com/
curl -v https://app.example.com/
```

### 3.3 Test Load Balancing

```bash
# Multiple requests to see different backend responses
echo "Testing load balancing across pods:"
for i in {1..10}; do
  echo "Request $i:"
  curl -s http://whoami.example.com/ | grep -E "(Hostname|IP)"
  echo "---"
done
```

### 3.4 Test Header Forwarding

```bash
# Check if headers are properly forwarded
curl -H "X-Forwarded-For: 1.2.3.4" http://whoami.example.com/ | grep -i "X-Forwarded"
curl -H "X-Real-IP: 5.6.7.8" http://whoami.example.com/ | grep -i "Real-IP"
```

## Phase 4: Browser Testing

### 4.1 Test in Web Browser

1. **Open your browser** and navigate to:
   - `http://whoami.example.com`
   - `http://app.example.com`

2. **Check browser developer tools**:
   - Network tab to see request/response headers
   - Verify X-Forwarded-Proto, X-Forwarded-For headers
   - Check response times

3. **Test multiple refreshes** to verify load balancing

### 4.2 Test HTTPS (if configured)

1. Navigate to:
   - `https://whoami.example.com`
   - `https://app.example.com`

2. Check SSL certificate details in browser
3. Verify security headers in developer tools

## Phase 5: Performance Testing

### 5.1 Basic Load Testing with curl

```bash
# Simple concurrent test
for i in {1..20}; do
  curl -s http://whoami.example.com/ &
done
wait

# Measure response times
time curl -s http://whoami.example.com/ > /dev/null
```

### 5.2 Load Testing with Apache Bench (ab)

```bash
# Install Apache Bench
sudo apt-get install apache2-utils

# Run load test
ab -n 1000 -c 10 http://whoami.example.com/
ab -n 1000 -c 10 http://app.example.com/

# Test with Host header
ab -n 1000 -c 10 -H "Host: whoami.example.com" http://your-haproxy-ip/
```

### 5.3 Monitor During Load Testing

```bash
# Monitor HAProxy stats during load test
watch -n 1 'curl -s http://your-haproxy-ip:8404/stats | grep -A 10 "kubernetes_traefik"'

# Monitor Kubernetes pods
kubectl top pods
kubectl get pods -w

# Monitor Traefik logs
kubectl logs -f -n traefik-system deployment/traefik
```

## Phase 6: Failure Testing

### 6.1 Test Backend Failures

```bash
# Scale down application to test failover
kubectl scale deployment whoami-app --replicas=1

# Test continued availability
curl http://whoami.example.com/

# Scale back up
kubectl scale deployment whoami-app --replicas=3
```

### 6.2 Test Node Failures

```bash
# Simulate node failure by stopping kubelet on one node
# (Do this on worker1 node)
sudo systemctl stop kubelet

# Test that HAProxy continues to route to other nodes
for i in {1..10}; do curl -s http://whoami.example.com/; done

# Restart kubelet
sudo systemctl start kubelet
```

### 6.3 Test HAProxy Failure Scenarios

```bash
# Test with one backend server down
# Modify haproxy.cfg to comment out one server, reload config

# For Docker:
docker exec haproxy haproxy -f /usr/local/etc/haproxy/haproxy.cfg -sf $(docker exec haproxy cat /var/run/haproxy.pid)

# Test continued operation
curl http://whoami.example.com/
```

## Phase 7: Monitoring and Observability

### 7.1 Real-time Monitoring Commands

```bash
# Monitor HAProxy logs (Docker)
docker logs -f haproxy

# Monitor HAProxy logs (native)
sudo tail -f /var/log/haproxy.log

# Monitor Traefik logs
kubectl logs -f -n traefik-system deployment/traefik

# Monitor application logs
kubectl logs -f -l app=whoami
kubectl logs -f -l app=nginx-sample
```

### 7.2 Key Metrics to Watch

```bash
# HAProxy metrics from stats page:
curl -s http://your-haproxy-ip:8404/stats | grep -E "(Session rate|Response time|Queue|Errors)"

# Kubernetes metrics:
kubectl top nodes
kubectl top pods

# Check service endpoints
kubectl get endpoints whoami-service
kubectl get endpoints nginx-service
```

## Troubleshooting Quick Checks

### When Things Don't Work

1. **Check /etc/hosts entries**:
   ```bash
   grep -E "(whoami|app)\.example\.com" /etc/hosts
   ```

2. **Verify DNS resolution**:
   ```bash
   nslookup whoami.example.com
   nslookup app.example.com
   ```

3. **Test direct IP access**:
   ```bash
   curl -H "Host: whoami.example.com" http://YOUR_HAPROXY_IP/
   ```

4. **Check all services are running**:
   ```bash
   # HAProxy status
   systemctl status haproxy  # or docker ps | grep haproxy
   
   # Kubernetes components
   kubectl get pods --all-namespaces | grep -E "(traefik|whoami|nginx)"
   ```

5. **Verify port accessibility**:
   ```bash
   nc -zv YOUR_HAPROXY_IP 80
   nc -zv 192.168.150.140 30080
   ```

## Success Criteria

Your setup is working correctly if:

- ✅ HAProxy stats page shows all backends as "UP"
- ✅ Browser can access both sample applications via domain names
- ✅ Multiple requests show different pod hostnames (load balancing)
- ✅ Headers are properly forwarded (visible in whoami output)
- ✅ HTTPS works (if configured)
- ✅ System continues working with one backend server down
- ✅ Response times are reasonable (< 100ms for local setup)

## Next Steps

Once testing is complete:
- Configure real domain names and DNS
- Set up proper SSL certificates
- Configure monitoring and alerting
- Implement backup and disaster recovery procedures
- Scale applications based on load testing results