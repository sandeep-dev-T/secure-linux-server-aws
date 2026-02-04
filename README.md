# Secure Linux Server Setup on AWS (RHCE Style Project)

This project demonstrates how to set up and secure a Linux server on AWS EC2 using real system administration practices.

## 🔧 Environment
- AWS EC2 (Amazon Linux 2023)
- SSH Key-based authentication
- firewalld
- Linux user and permission management

## 🚀 Tasks Performed

### 1. Server Initialization
- Launched EC2 instance
- Connected using SSH key
- Updated system packages
- Set custom hostname

### 2. User & Role Management
Created users:
- adminuser (sudo access)
- devuser (developer access)
- audituser (read-only access)

Created group:
- devgroup

Assigned roles using groups and permissions.

### 3. File Permission Architecture
Created project directory structure:

/project
├── devdata
├── auditlogs
└── adminonly

Applied ownership and chmod rules to restrict access.

### 4. SSH Hardening
- Disabled root login
- Disabled password authentication
- Allowed SSH only for adminuser and devuser
- Configured authorized_keys for new users

### 5. Firewall Configuration
- Installed and enabled firewalld
- Allowed only SSH and HTTP services
- Verified firewall rules

## 🎯 Outcome
This project simulates real-world Linux server hardening and administration tasks performed by system administrators and RHCE professionals.

## 👨‍💻 Author
Sandeep Dev T
# secure-linux-server-aws
Secure Linux server setup on AWS with SSH hardening, user roles, file permissions, and firewall configuration
