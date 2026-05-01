# 🚀 Cloud Engineering Project – LAMP Stack Web Application Deployment

## 📌 Project Overview

In this project, I was tasked with deploying a basic web application for a startup using a cloud environment.
 The goal was to demonstrate practical knowledge of:

- Linux system administration  
- Networking and protocols  
- Cloud infrastructure (AWS EC2)  
- Automation using Ansible  
- Database integration  
- Technical documentation  

The system I built consists of:

- 1 Web Server (Apache + PHP)  
- 1 Database Server (MySQL)  
- A simple PHP application connected to the database  

---

## 🧱 Step 1: Infrastructure Setup (AWS EC2)

### 🔹 Instances Created
- Web Server  
- Database Server  

Both instances were launched using Ubuntu.

---

### 🔐 Security Group Configuration

#### Web Server:
- Port 22 (SSH) → Allowed from my anywhere
- Port 80 (HTTP) → Allowed from anywhere 

#### Database Server:
- Port 22 (SSH) → Allowed from my anywhere 
- Port 3306 (MySQL) → Allowed ONLY from Web Server private IP 

> ⚠️ The database was not publicly accessible for security reasons.

---

## ⚙️ Step 2: LAMP Stack Setup Using Ansible

### 🖥️ Inventory File

###Ansible Playbook
---
- name: Configure Web Server
  hosts: web
  become: yes

  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Install PHP
      apt:
        name: php
        state: present

    - name: Start Apache
      service:
        name: apache2
        state: started
        enabled: true
un Playbook
ansible-playbook -i inventory.yml playbook.yml

##step 3: Database Server Setup (MySQL)
Install MySQL
sudo apt update
sudo apt install mysql-server -y
Secure MySQL
sudo mysql_secure_installation

Create Database and Table
CREATE DATABASE studentdb;

USE studentdb;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO students (name) VALUES ('john doe');

##Enable Remote Access

Edit:

/etc/mysql/mysql.conf.d/mysqld.cnf

Change:

bind-address = 0.0.0.0

Restart MySQL:

sudo systemctl restart mysql

## Step 4: Web Application (PHP)
Create File
sudo nano /var/www/html/index.php
PHP Code
<?php
$servername = "<DB_PRIVATE_IP>";
$username = "root";
$password = "";
$dbname = "studentdb";

$conn = new mysqli($servername, $username, $password, $dbname);

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$sql = "SELECT * FROM students";
$result = $conn->query($sql);

echo "<h1>Welcome, My Name is [Your Name]</h1>";
echo "<p>Server IP: " . $_SERVER['SERVER_ADDR'] . "</p>";

if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo "ID: " . $row["id"]. " - Name: " . $row["name"]. "<br>";
    }
} else {
    echo "No data found";
}

$conn->close();
?>

## Step 5: Architecture Overview
 Request Flow
User enters Web Server IP in browser
Request goes through the internet
Apache receives the request
PHP processes it
PHP connects to MySQL via private IP
Database returns data
Server sends response back to user

 Scalable Design (Future)
Add Load Balancer
Add another Web Server

Benefits:

High availability
Better performance
Fault tolerance

## Networking & Protocols Explained
1. TCP Connection

2. HTTP Request
Browser sends GET request
3. Server Processing
Apache + PHP handle request
4. Database Communication
Uses port 3306
Private IP for security
5. HTTP Response
Server returns HTML to browser

## Benefits of This Setup
Improved security
Scalable architecture
Automation with Ansible
Easy maintenance

## Role of Ansible
Automated server setup
Reduced manual errors
Reusable configuration
Faster deployment

## Deliverables
Web app screenshot on cli
EC2 instances screenshot
Ansible inventory screenshot
Playbook screenshot
CLI execution proof
MySQL setup proof
Architecture diagram

