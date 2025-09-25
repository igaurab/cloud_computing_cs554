# CS554 PROJECT 1 - SYSTEM DESIGN DOCUMENT

## System Architecture

![alt text](images/system.png)

## Directory Structure
```
/home/ec2-user/p1/
├── server.js              # Primary server file
├── package.json           # Node.js package manifest
├── package-lock.json      # Dependency version lock
└── node_modules/          # Third-party modules

/etc/systemd/system/
└── p1.service            # Service daemon configuration

/etc/nginx/conf.d/
└── default.conf          # Reverse proxy settings

/etc/letsencrypt/live/igaurab.duckdns.org/
├── fullchain.pem         # TLS certificate chain
└── privkey.pem           # Certificate private key
```

## System Components

### 1. Web Server Layer - nginx Proxy
**Function**: HTTP server and TLS endpoint

**Settings File**: `/etc/nginx/conf.d/default.conf`

**Primary Capabilities**:
- TLS/SSL encryption using Let's Encrypt certificates
- Permanent HTTP-to-HTTPS redirection (301 status)
- Proxying requests to backend Node.js service
- Client header preservation for upstream forwarding

**Protection Measures**:
- Automated SSL certificate management and renewal
- Hardened TLS configuration through Certbot
- DNS verification via DuckDNS service (`igaurab.duckdns.org`)

### 2. Backend Layer - Node.js Service
**Environment**: Node.js v16.20.2

**Listening Port**: 8080 (localhost only)

**Main File**: `server.js`

**Endpoint Definition**:
```
GET /convert?lbs={numeric_value}
```

**Input Parameters**:
- `lbs` (mandatory): Numeric value representing pounds for kilogram conversion

**Output Structure**:
```json
{
  "lbs": 150,
  "kg": 68.039,
  "formula": "kg = lbs * 0.45359237"
}
```

**Exception Handling**:
- `400 Bad Request`: Absent or malformed `lbs` parameter
- `422 Unprocessable Entity`: Invalid values (negative or infinite numbers)

### 3. Service Controller - systemd Daemon
**Role**: Application process control and system integration

**Configuration Path**: `/etc/systemd/system/p1.service`

**Service Definition**:
```ini
[Unit]
Description=CS554 Project 1 Node.js server
After=network.target
StartLimitIntervalSec=0

[Service]
Type=simple
Restart=always
RestartSec=1
User=ec2-user
ExecStart=/home/ec2-user/.nvm/versions/node/v16.20.2/bin/node server.js
WorkingDirectory=/home/ec2-user/p1
Environment=NODE_ENV=production
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

**Advantages**:
- Automated service recovery upon crashes
- Boot-time initialization support
- Secure execution context (non-privileged user)
- Unified logging through systemd journal

#### Service Logs

![alt text](images/systemd_status_log.png)

## Request Processing Flow

1. **Incoming Request**: HTTPS call to `https://igaurab.duckdns.org/convert?lbs=150`
2. **TLS Processing**: nginx manages encryption/decryption operations
3. **Request Forwarding**: nginx routes traffic to Node.js at `http://127.0.0.1:8080`
4. **Data Processing**: Node.js validates parameters and executes conversion logic
5. **Result Formation**: JSON response containing conversion outcome
6. **Response Encryption**: nginx encrypts output before client transmission

## Security Framework

### TLS/SSL Setup
- **Certification Provider**: Let's Encrypt (cost-free, verified CA)
- **Certificate Location**: `/etc/letsencrypt/live/igaurab.duckdns.org/`
- **Renewal Process**: Automated via Certbot systemd scheduler
- **Security Rating**: A+ (utilizing Certbot's hardened configurations)

**Certificate Setup Command**:
```bash
sudo certbot --nginx -d igaurab.duckdns.org
```

![Screenshot of Certificate Log](images/log_add_certificate.png)

SSL Info: `openssl s_client -connect igaurab.duckdns.org:443 -servername igaurab.duckdns.org`

![alt text](images/check_certificate.png)

### Input Protection
- Parameter validation for numerical inputs
- Boundary verification (positive, finite values only)
- Appropriate HTTP response codes for various error scenarios  
- Process containment (executes under ec2-user account, not root)

### Infrastructure Security
- SSH connectivity limited to private IP addresses exclusively
- Minimal port exposure (ports 80, 443 only)
- Backend service port (8080) isolated from external access

## Infrastructure Deployment

### Platform Specifications
- **Cloud Provider**: AWS EC2 infrastructure    
- **OS Distribution**: Amazon Linux 2
- **Machine Configuration**: t2.micro
- **Hostname**: DuckDNS complimentary dynamic DNS

### Port Configuration
- **HTTP Port 80**: Forwards traffic to HTTPS
- **HTTPS Port 443**: Primary service endpoint
- **Backend Port 8080**: Node.js service (internal access only)
- **SSH Port 22**: Limited to private IP ranges

### AWS Security Group Rules
```
Ingress Configuration:
- SSH (22): Private IP exclusively (/32)
- HTTP (80): 0.0.0.0/0 (Let's Encrypt verification and redirects)
- HTTPS (443): 0.0.0.0/0 (primary service access)

Egress Configuration:
- All protocols: 0.0.0.0/0 (standard configuration)
```
![Security Groups](./images/security_groups.png)

## Observability and Event Tracking

### Service Logging
- **systemd Journal**: Consolidated application output logging
- **nginx Logging**: Request and error event tracking
- **Certificate Logs**: SSL management event recording

### Log File Locations
- Service logs: `sudo journalctl -u p1`
- nginx request/error logs: `/var/log/nginx/`
- Certificate management logs: `/var/log/letsencrypt/`

### Log Operations
```bash
# Monitor application events
sudo journalctl -u p1 -f
# Monitor nginx activity
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# Verify certificate details
sudo certbot certificates
```

![journalctl logs](images/journalctl_logs.png)

## Process Administration

### Service Operations
```bash
# Initialize service
sudo systemctl start p1

# Terminate service
sudo systemctl stop p1

# Reload service
sudo systemctl restart p1

# Query service state
sudo systemctl status p1

# Configure auto-launch at startup
sudo systemctl enable p1
```

### Web Server Operations
```bash
# Validate configuration syntax
sudo nginx -t

# Apply configuration changes
sudo systemctl reload nginx

# Restart web server
sudo systemctl restart nginx
```

## System Maintenance

### Certificate Management
- **Automated renewal**: Controlled by systemd scheduler (`certbot-renew.timer`)
- **Manual renewal**: `sudo certbot renew`
- **Status verification**: `sudo certbot certificates`

### Code Deployment
```bash
# Access project directory
cd /home/ec2-user/p1

# Deploy application changes
# (version control pulls, file modifications, etc.)

# Apply changes by restarting service
sudo systemctl restart p1
```

### Platform Updates
```bash
# Refresh Amazon Linux packages
sudo yum update -y

# Upgrade Node.js dependencies
cd /home/ec2-user/p1
npm update
```

## Quality Assurance

### Feature Validation
```bash
# Verify HTTP redirection
curl -I http://igaurab.duckdns.org

# Test HTTPS functionality
curl https://igaurab.duckdns.org/convert?lbs=150

# Validate error responses
curl https://igaurab.duckdns.org/convert?lbs=invalid
```

### System Verification
```bash
# Examine service states
sudo systemctl status p1 nginx

# Verify internal communication
curl http://127.0.0.1:8080/convert?lbs=100

# Confirm SSL certificate validity
openssl s_client -connect igaurab.duckdns.org:443 -servername igaurab.duckdns.org
```