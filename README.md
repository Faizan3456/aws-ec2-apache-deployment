# AWS EC2 Apache Deployment

## Overview
This project demonstrates provisioning an AWS EC2 instance, configuring network security, installing the Apache HTTP server, and deploying a custom static web page.  
The goal of this lab is to build foundational DevOps skills by working directly with cloud infrastructure and Linux servers.

---

## Architecture
- AWS EC2 (Amazon Linux 2023)
- Security Group (SSH + HTTP)
- Apache HTTP Server

---

## Steps Performed
1. Created an IAM user and secured the root account
2. Launched an EC2 instance using Amazon Linux 2023
3. Configured a security group to allow SSH and HTTP traffic
4. Connected to the instance using EC2 Instance Connect
5. Installed and enabled Apache HTTP Server
6. Deployed a custom `index.html` file in `/var/www/html`
7. Verified the deployment locally and via public browser access

---

## Security Considerations
- SSH access restricted to **My IP** after initial setup
- HTTP (port 80) open only for web access
- Root account not used for daily operations
- Principle of least privilege applied

---

## Result
A publicly accessible web page successfully hosted on an AWS EC2 instance and served by Apache.

---

## Screenshot
![Apache running on AWS EC2](https://github.com/user-attachments/assets/1b50eb41-794c-478d-b3be-452c841b98fa)

---

## Commands Used
```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
