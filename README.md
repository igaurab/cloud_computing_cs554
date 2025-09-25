# CS554 Project 1 - Pounds to Kilograms Converter API

A simple REST API service that converts pounds to kilograms, deployed on AWS EC2 with HTTPS support.

## 🌐 Live Endpoint
- **Domain**: https://igaurab.duckdns.org
- **API Endpoint**: https://igaurab.duckdns.org/convert?lbs={number}
- **Public IP**: 18.189.155.9
- **Domain**: igaurab.duckdns.org

![alt text](images/curl.png)


## 📋 Prerequisites
- AWS EC2 instance
- Domain name (DuckDNS)
- Node.js
- nginx
- SSL certificate (Let's Encrypt)

## 🚀 Installation & Setup

### 1. Clone Repository
```bash
git clone https://github.com/igaurab/cloud_computing_cs554.git
cd cloud_computing_cs554
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment
```bash
mkdir -p /home/ec2-user/p1
cp * /home/ec2-user/p1/
cd /home/ec2-user/p1
```

### 4. Install & Configure nginx
```bash
# Install nginx
sudo yum install -y nginx

# Configure nginx proxy
sudo bash -c 'cat > /etc/nginx/conf.d/default.conf << "EOF"

server {
    server_name igaurab.duckdns.org;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/igaurab.duckdns.org/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/igaurab.duckdns.org/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = igaurab.duckdns.org) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name igaurab.duckdns.org;
    return 404; # managed by Certbot
}
EOF'

# Test and start nginx
sudo nginx -t
sudo systemctl enable --now nginx
```

### 5. Set up SSL Certificate
```bash
# Install certbot
sudo yum install -y epel-release
sudo yum install -y certbot python3-certbot-nginx

# Get SSL certificate
sudo certbot --nginx -d igaurab.duckdns.org
```

### 6. Create systemd Service
```bash
sudo bash -c 'cat > /etc/systemd/system/p1.service << "EOF"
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
EOF'

# Enable and start service
sudo systemctl daemon-reload
sudo systemctl enable --now p1
```

## 🏃‍♂️ Running the Application

### Start Services
```bash
# Start Node.js service
sudo systemctl start p1

# Start nginx
sudo systemctl start nginx

# Check status
sudo systemctl status p1
sudo systemctl status nginx
```

### Manual Testing (Development)
```bash
cd /home/ec2-user/p1
node server.js
```

## 🧪 Testing

### Health Check
```bash
# Test local connection
curl http://127.0.0.1:8080/convert?lbs=100

# Test public endpoint
curl https://igaurab.duckdns.org/convert?lbs=100
```

### API Examples

#### Valid Conversion Request
```bash
curl "https://igaurab.duckdns.org/convert?lbs=150"
```
**Expected Response:**
```json
{
  "lbs": 150,
  "kg": 68.039,
  "formula": "kg = lbs * 0.45359237"
}
```

#### Multiple Test Cases

Test file can be found at: `test.sh`

```bash
# Test various values
curl "https://igaurab.duckdns.org/convert?lbs=1"
curl "https://igaurab.duckdns.org/convert?lbs=100"
curl "https://igaurab.duckdns.org/convert?lbs=220"
curl "https://igaurab.duckdns.org/convert?lbs=0"
```

#### Error Cases
```bash
# Missing parameter
curl "https://igaurab.duckdns.org/convert"
# Expected: 400 Bad Request

# Invalid value
curl "https://igaurab.duckdns.org/convert?lbs=abc"
# Expected: 400 Bad Request

# Negative value
curl "https://igaurab.duckdns.org/convert?lbs=-10"
# Expected: 422 Unprocessable Entity
```

## 📊 Monitoring

### View Application Logs
```bash
# Real-time logs
sudo journalctl -u p1 -f

# Recent logs
sudo journalctl -u p1 -n 50

# nginx logs
sudo tail -f /var/log/nginx/access.log
```

### Service Status
```bash
# Check all services
sudo systemctl status p1 nginx

# Check listening ports
sudo netstat -tlnp | grep -E ':80|:443|:8080'
```

## 🔒 Security Configuration

### AWS Security Group Rules
```
Inbound Rules:
- SSH (22): Your IP/32
- HTTP (80): 0.0.0.0/0 (for SSL validation & redirects)
- HTTPS (443): 0.0.0.0/0 (main application access)

Outbound Rules:
- All traffic: 0.0.0.0/0 (default)
```

### Service Security
- Runs as non-root user (`ec2-user`)
- HTTPS-only in production
- Input validation for API parameters

### Cleanup

```
# Halt services during downtime
sudo systemctl stop p1 nginx

# Suspend EC2 instance
aws ec2 stop-instances --instance-ids <instance-id> 

# Remove instance upon project completion
aws ec2 terminate-instances --instance-ids <instance-id>
```
