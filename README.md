# Civic Issue Reporter

A static web application for reporting civic issues.

## Features
- Issue reporting UI
- Dashboard interface
- Responsive design

## Tech Stack
- HTML
- CSS
- JavaScript

## How to Run
Open index.html in your browser.
 EC2 DEPLOYMENT
 🚀 FULL CLEAN DEPLOYMENT PROCESS (Professional Version)
1️⃣ Create EC2 Instance

Choose Ubuntu

Allow inbound rule:

HTTP (Port 80)

SSH (Port 22)

Launch and connect via SSH:

ssh -i your-key.pem ubuntu@<public-ip>
2️⃣ Update Server
sudo apt update
sudo apt upgrade -y
3️⃣ Install Nginx
sudo apt install nginx -y

Check status:

sudo systemctl status nginx

Enable on boot:

sudo systemctl enable nginx
4️⃣ Clone GitHub Repo

Install git if needed:

sudo apt install git -y

Clone:

git clone https://github.com/penimalla/civic-issue-reporter-new.git

Go inside:

cd civic-issue-reporter-new
5️⃣ Deploy Files to Web Directory

Remove default nginx file:

sudo rm -rf /var/www/html/*

Copy your project:

sudo cp -r * /var/www/html/

Restart nginx:

sudo systemctl restart nginx
6️⃣ Access in Browser
http://<public-ip>

If it loads → deployment successful.
