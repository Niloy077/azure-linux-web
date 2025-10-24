# Azure Web Deployment Demo

This repository demonstrates deploying a small web project on **Azure Linux VM** using **Nginx**. It highlights my understanding of Linux, SSH, permissions, package installs, and web deployment basics.

---

## 🧩 Goal

Host a small web project on a Linux VM in Azure and demonstrate:

- Handling Linux terminal
- Using SSH for secure access
- Managing file permissions and server configuration
- Deploying a web project with Nginx

---

## 🚀 Live Demo

- VM IP: `[<INSERT_PUBLIC_IP>](http://20.187.148.251/)`  
- Nginx hosting the project: `[<INSERT_PUBLIC_IP>](http://20.187.148.251/)`  
  *(You can visit this IP to see the deployed site in action)*

---

## 📂 Project Files

The full web project is available in my main repository:

[Review_Point Repository](https://github.com/Niloy077/Review_Point)

> This repo only contains minimal files to demonstrate Azure deployment. Full HTML, CSS, JS, and image assets are in the main repository.

---

## 📝 Steps Demonstrated

1. **Provisioned an Azure Linux VM**  
   - Ubuntu Server 20.04 LTS  
   - Configured SSH keys for secure access

2. **Installed and configured Nginx**  
   - Verified that Nginx is running
   - Configured `/var/www/html` as the web root
   - Set `index.html` as the default landing page

3. **Uploaded project files from GitHub to VM**  
   - Used `git clone` to fetch the main project
   - Ensured correct file permissions for Nginx to serve content

4. **Accessing the site**  
   - Verified the site is live via VM public IP

---

## 📸 Screenshots


- **VM Overview**  
<img src="VM_Azure_portal.png" alt="Azure portal VM Overview" width="600">

- **Terminal / SSH Access**  
<img src="terminal_ssh_access.png" alt="Terminal SSH Access" width="600">

- **Nginx Status**  
<img src="nginx status.png" alt="Nginx Status" width="600">

- **Deployed Site**  
<img src="deployed.png" alt="Deployed Site" width="600">

---

## ⚙️ Skills Highlighted

- Azure VM provisioning
- Linux terminal usage
- SSH key management
- File permissions and ownership
- Nginx setup and configuration
- Deploying web content from GitHub
