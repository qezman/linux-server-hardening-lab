# Linux Server Hardening Lab

## Project Overview

This project demonstrates fundamental Linux system administration and security hardening techniques on an Ubuntu server.

The objective is to simulate real-world tasks performed by system administrators when securing a newly deployed Linux server.

---

## Environment

* Platform: AWS EC2
* Operating System: Ubuntu Server
* Access Method: SSH
* Tools Used:

  * OpenSSH
  * UFW Firewall
  * Fail2Ban

---

## Tasks Performed

### 1. User and Group Management

A new user and group were created to implement role-based access control.

### 2. File Permission Management

A secured directory was created and restricted using Linux file permissions.

### 3. SSH Hardening

The SSH configuration was modified to improve security by:

* Changing the default SSH port
* Disabling root login
* Disabling password authentication

### 4. Firewall Configuration

UFW firewall rules were configured to allow only required services.

### 5. Fail2Ban Installation

Fail2Ban was installed to protect the server from brute-force login attempts.

---

## Screenshots

Screenshots of configuration verification are included in the **screenshots** directory.

---

## Skills Demonstrated

* Linux system administration
* User and group management
* File permission management
* SSH hardening
* Firewall configuration
* Server security
