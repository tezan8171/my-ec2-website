# Web Hosting on AWS EC2

This is a simple project that demonstrates how to host a web page on an AWS EC2 instance using Apache Web Server.

## ✅ What it Does

- Launches a free EC2 instance on AWS
- Installs Apache (httpd) to serve web pages
- Uploads a basic HTML file
- Accesses the website using EC2's public IP

## 🧾 Steps to Deploy

1. Launch EC2 (Amazon Linux 2023, t2.micro)
2. Allow HTTP (port 80) and SSH (port 22)
3. SSH into the instance using key:
   ```bash
   ssh -i "your-key.pem" ec2-user@your-public-ip


Install Apache:
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd


Upload index.html to /var/www/html/:
sudo mv index.html /var/www/html/index.html


Open the website in your browser:
http://your-public-ip


💻 Tools Used

AWS EC2

Amazon Linux

Apache (httpd)

SSH

Windows PowerShell

📸 Screenshots (Add Later)
EC2 setup

Website running in browser

ec2-web-hosting/
├── index.html
└── README.md
