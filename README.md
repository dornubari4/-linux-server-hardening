# Linux Server Hardening on Azure (Ubuntu)

## Overview
This project demonstrates basic Linux server hardening practices on an Ubuntu virtual machine hosted on Microsoft Azure,   including user management, SSH security, and firewall configuration. 
The goal is to improve server security by applying standard best practices used in real-world DevOps environments.

---

## Objectives
- Secure SSH access
- Apply user and permission management
- Configure a firewall
- Reduce attack surface on a Linux server

---

## Environment
- Cloud Provider: Microsoft Azure
- OS: Ubuntu 20.04 LTS
- Server Type: Azure Virtual Machine (B1s)

---

## Hardening Steps Performed

### 1. User Management
- Created a non-root user
- Added user to sudo group
- Disabled direct root login

### 2. SSH Security
- Configured SSH key-based authentication
- Disabled password authentication
- Changed default SSH settings for improved security

### 3. Firewall Configuration
- Enabled UFW firewall
- Allowed SSH traffic only
- Blocked all other incoming traffic by default

### 4. System Updates
- Updated system packages
- Enabled automatic security updates

---

## Verification
- Confirmed SSH access using the new user
- Verified firewall rules
- Ensured root login is disabled

---

## Key Learnings
- Importance of least-privilege access
- Securing SSH is critical for server protection
- Basic hardening significantly reduces security risks

---

## Next Improvements
- Install intrusion detection tools (Fail2Ban)
- Set up monitoring and alerting
- Automate hardening using scripts

---

## Author
**Dornubari Nakwaasah**  
DevOps Engineer  
