# Sahyadri College of Engineering & Management Website

## Overview

This project is a responsive, single-page website developed for **Sahyadri College of Engineering & Management**. The website provides a modern and interactive interface to present information about the institution, including its vision, mission, and the Clouds Club.

The application is built entirely using **HTML5** and **CSS3**, with all styling embedded within a single HTML file for simplicity and portability.

---

# Features

* Responsive single-page website
* Modern and clean user interface
* Hero section with attractive design
* About the College section
* Vision of the College
* Mission of the College
* About the Clouds Club
* Professional outro section
* Smooth scrolling navigation
* Mobile-friendly layout
* Single HTML file with embedded CSS
* Easy to customize and deploy

---

# Technologies Used

* HTML5
* CSS3
* Google Fonts (Poppins)

No external CSS frameworks or JavaScript libraries are required.

---

# Project Structure

```text
Sahyadri-Website/
│
├── index.html
└── README.md
```

The complete website is contained within **index.html**.

---

# Prerequisites

To run this project, you only need:

* A modern web browser (Google Chrome, Microsoft Edge, Firefox, Safari, etc.)
* (Optional) Visual Studio Code with the Live Server extension for development

---

# Setup Instructions

## Method 1 – Open Directly

1. Download or clone the project.
2. Navigate to the project folder.
3. Double-click **index.html**.

The website will open in your default web browser.

---

## Method 2 – Visual Studio Code

### Step 1

Open the project folder in **Visual Studio Code**.

### Step 2

Install the **Live Server** extension.

### Step 3

Right-click on **index.html**.

### Step 4

Select **Open with Live Server**.

The website will automatically launch in your browser.

---

# Deployment on AWS EC2 (Ubuntu)

## Step 1 – Launch an EC2 Instance

Create an Ubuntu EC2 instance with the following configuration:

* Ubuntu 22.04 LTS
* t2.micro (Free Tier)
* 10 GB Storage

### Configure Security Group

Allow the following inbound rules:

| Port | Protocol | Purpose                   |
| ---- | -------- | ------------------------- |
| 22   | SSH      | Remote Login              |
| 80   | HTTP     | Website                   |
| 443  | HTTPS    | Secure Website (Optional) |

---

## Step 2 – Connect to EC2

Using SSH:

```bash
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

Example:

```bash
ssh -i sahyadri.pem ubuntu@13.235.xxx.xxx
```

---

## Step 3 – Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Step 4 – Install Apache Web Server

```bash
sudo apt install apache2 -y
```

Check Apache status:

```bash
sudo systemctl status apache2
```

Enable Apache at startup:

```bash
sudo systemctl enable apache2
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

## Step 5 – Verify Apache

Open:

```
http://YOUR_PUBLIC_IP
```

You should see the default Apache page.

---

## Step 6 – Upload Website Files

Copy your HTML file to the server:

```bash
scp -i your-key.pem index.html ubuntu@YOUR_PUBLIC_IP:/home/ubuntu/
```

SSH into the server:

```bash
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

Move the website:

```bash
sudo mv /home/ubuntu/index.html /var/www/html/
```

Set permissions:

```bash
sudo chmod 644 /var/www/html/index.html
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

---

# Viewing the Website

Open any browser and visit:

```
http://YOUR_PUBLIC_IP
```

Example:

```
http://13.235.xxx.xxx
```

Your website should now be live.

---

# Optional: Configure a Domain

If you own a domain name:

1. Go to your DNS provider.
2. Create an **A Record**.
3. Point it to your EC2 Public IP.
4. Wait for DNS propagation.

Access your site using:

```
http://yourdomain.com
```

---

# Optional: Enable HTTPS

Install Certbot:

```bash
sudo apt install certbot python3-certbot-apache -y
```

Generate an SSL certificate:

```bash
sudo certbot --apache
```

Follow the prompts to enable HTTPS.

---

# Updating the Website

Whenever changes are made:

Copy the updated file:

```bash
sudo cp index.html /var/www/html/
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

Refresh your browser.

---

# Browser Compatibility

The website is compatible with:

* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari
* Opera
* Brave

---

# Customization

The following elements can be easily modified:

* College Name
* Hero Banner
* Background Image
* About Section
* Vision
* Mission
* Clouds Club Information
* Theme Colors
* Typography
* Navigation Menu
* Footer Content

---

# Future Improvements

Potential enhancements include:

* Student Login Portal
* Faculty Dashboard
* Placement Statistics
* Event Management System
* Gallery Page
* News & Announcements
* Contact Form Backend
* Database Integration
* Admin Dashboard
* Authentication
* Dark Mode
* Interactive Animations
* Multi-page Website
* CMS Integration

---

# Troubleshooting

### Website is not opening

* Ensure Apache is running:

```bash
sudo systemctl status apache2
```

Restart if necessary:

```bash
sudo systemctl restart apache2
```

---

### Port 80 is blocked

Verify that your EC2 Security Group allows inbound HTTP (Port 80).

---

### Changes are not visible

Clear your browser cache or perform a hard refresh.

---

### Permission Issues

Run:

```bash
sudo chmod 644 /var/www/html/index.html
```

---

# License

This project is intended for **educational, academic, and demonstration purposes**. It may be modified, extended, and customized to meet institutional or organizational requirements.

---

# Author

Developed as a responsive single-page website for **Sahyadri College of Engineering & Management**, showcasing the institution's vision, mission, and the **Clouds Club** using modern web design principles with HTML and CSS.
