# HAProxy Installation and Configuration Guide

## Installation Methods

### Method 1: Using Docker (Recommended for testing)

```bash
# Create HAProxy directory
mkdir -p /opt/haproxy/config

# Copy your haproxy.cfg to the config directory
cp haproxy.cfg /opt/haproxy/config/

# Run HAProxy in Docker
docker run -d \
  --name haproxy \
  --restart unless-stopped \
  -p 80:80 \
  -p 443:443 \
  -p 8404:8404 \
  -v /opt/haproxy/config:/usr/local/etc/haproxy:ro \
  haproxy:2.8-alpine
```

### Method 2: Native Installation on Ubuntu/Debian

```bash
# Install HAProxy
sudo apt update
sudo apt install haproxy

# Backup original config
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.backup

# Copy your configuration
sudo cp haproxy.cfg /etc/haproxy/haproxy.cfg

# Test configuration
sudo haproxy -c -f /etc/haproxy/haproxy.cfg

# Start/restart HAProxy
sudo systemctl restart haproxy
sudo systemctl enable haproxy

# Check status
sudo systemctl status haproxy
```

### Method 3: Using Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  haproxy:
    image: haproxy:2.8-alpine
    container_name: haproxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "8404:8404"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
      - ./ssl:/etc/ssl/certs:ro  # If using SSL termination
    networks:
      - frontend
networks:
  frontend:
    driver: bridge
```

Run with:
```bash
docker-compose up -d
```

## SSL/TLS Configuration

### Option 1: SSL Termination at HAProxy

If you want HAProxy to handle SSL termination:

1. **Create SSL certificate** (self-signed for testing):
```bash
# Create self-signed certificate
openssl req -x509 -newkey rsa:4096 -keyout example.com.key -out example.com.crt -days 365 -nodes -subj "/CN=example.com"

# Combine certificate and key (required by HAProxy)
cat example.com.crt example.com.key > example.com.pem

# Copy to appropriate location
sudo mkdir -p /etc/ssl/certs
sudo cp example.com.pem /etc/ssl/certs/
```

2. **Use the main `haproxy.cfg`** configuration

### Option 2: SSL Passthrough

If you want Traefik to handle SSL termination:

1. **Use the `haproxy-passthrough.cfg`** configuration
2. Configure SSL certificates in Traefik/Kubernetes instead

## Configuration Options Explained

### Main HAProxy Configuration (`haproxy.cfg`)

**Key Features:**
- SSL termination at HAProxy
- Proper header forwarding (X-Forwarded-Proto, X-Forwarded-For)
- Round-robin load balancing across all K8s nodes
- Health checks for backend servers
- Statistics interface on port 8404
- Security headers for HTTPS

**Use when:**
- You want centralized SSL management
- You have SSL certificates available
- You want to offload SSL processing from Kubernetes

### Passthrough Configuration (`haproxy-passthrough.cfg`)

**Key Features:**
- SSL passthrough (no termination at HAProxy)
- TCP mode for HTTPS traffic
- Simpler configuration
- Let's Encrypt/cert-manager works seamlessly

**Use when:**
- Traefik manages SSL certificates (Let's Encrypt)
- You want end-to-end encryption
- Certificates are managed within Kubernetes

## Health Checks and Monitoring

### Built-in Statistics

Access HAProxy stats at: `http://your-haproxy-ip:8404/stats`

### Log Configuration

For Docker:
```bash
# View logs
docker logs haproxy -f
```

For native installation:
```bash
# View logs
sudo tail -f /var/log/haproxy.log

# If logs don't appear, configure rsyslog:
echo '$ModLoad imudp' | sudo tee -a /etc/rsyslog.conf
echo '$UDPServerRun 514' | sudo tee -a /etc/rsyslog.conf
echo '$UDPServerAddress 127.0.0.1' | sudo tee -a /etc/rsyslog.conf
echo 'local0.* /var/log/haproxy.log' | sudo tee -a /etc/rsyslog.conf
sudo systemctl restart rsyslog
```

## Testing the Configuration

### 1. Test HAProxy Configuration

```bash
# Test configuration syntax
haproxy -c -f haproxy.cfg

# Expected output: Configuration file is valid
```

### 2. Test Backend Connectivity

```bash
# Test direct connection to Traefik NodePort
curl -H "Host: test.example.com" http://192.168.150.140:30080

# Test through HAProxy
curl -H "Host: test.example.com" http://your-haproxy-ip:80
```

### 3. Monitor in Real-time

```bash
# Watch HAProxy stats
watch -n 2 'curl -s http://your-haproxy-ip:8404/stats | grep -A 10 "kubernetes_traefik"'
```