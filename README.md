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
