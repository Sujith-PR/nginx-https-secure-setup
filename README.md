# Secure Nginx HTTPS Deployment with Access Control

## Project Overview
This project demonstrates a secure Nginx configuration on Ubuntu with multiple security layers including SSL encryption, IP-based access restriction, and Basic Authentication.

## Technologies Used
- Ubuntu Linux
- Nginx
- OpenSSL
- Apache2-utils (htpasswd)

## Implementation Steps

### 1. SSL Certificate Generation
Generated a self-signed SSL certificate using OpenSSL.

### 2. HTTPS Configuration
Configured Nginx to listen on port 443 with SSL enabled.

### 3. IP-Based Access Restriction
Restricted access to a specific subnet using:

### 4. Basic Authentication
Protected `/docs` directory using `.htpasswd` file.

### 5. Validation
- Tested configuration using `nginx -t`
- Restarted service using `systemctl`
- Verified port 443 using `ss -tulnp`

## Security Layers Implemented
1. SSL/TLS encryption
2. Network-level restriction
3. Application-level authentication

## Outcome
Successfully deployed a secure and restricted HTTPS web server environment.
---

## Commands Used

### Install Nginx
```bash
sudo apt update
sudo apt install nginx -y
```

### Generate Self-Signed SSL Certificate
```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/nginx/ssl/nginx.key \
-out /etc/nginx/ssl/nginx.crt
```

### Configure Nginx
```bash
sudo nano /etc/nginx/sites-available/default
```

### Create Authentication File
```bash
sudo apt install apache2-utils -y
sudo htpasswd -c /etc/nginx/.docs_auth username
```

### Test and Restart Nginx
```bash
sudo nginx -t
sudo systemctl restart nginx
```

### Verify Port 443
```bash
sudo ss -tulnp | grep 443
```

### Git Commands Used
```bash
git init
git add .
git commit -m "Initial commit - Secure Nginx HTTPS setup documentation"
git branch -M main
git remote add origin https://github.com/Sujith-PR/nginx-https-secure-setup.git
git push -u origin main
```
