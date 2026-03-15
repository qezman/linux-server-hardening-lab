# Linux Server Hardening Commands

## User and Group Management

Create a user:

```
sudo adduser devuser
```

Create a group:

```
sudo groupadd cloudteam
```

Add user to group:

```
sudo usermod -aG cloudteam devuser
```

Verify:

```
groups devuser
```

---

## File Permissions

Create project directory:

```
sudo mkdir /srv/project
```

Assign ownership:

```
sudo chown root:cloudteam /srv/project
```

Set permissions:

```
sudo chmod 770 /srv/project
```

Verify permissions:

```
ls -ld /srv/project
```

---

## SSH Hardening

Edit SSH configuration:

```
sudo nano /etc/ssh/sshd_config
```

Modify:

```
Port 2222
PermitRootLogin no
PasswordAuthentication no
```

Restart SSH service:

```
sudo systemctl restart ssh
```

Check status:

```
sudo systemctl status ssh
```

---

## Firewall Configuration

Install UFW:

```
sudo apt install ufw
```

Allow SSH on custom port:

```
sudo ufw allow 2222/tcp
```

Allow HTTP:

```
sudo ufw allow 80/tcp
```

Enable firewall:

```
sudo ufw enable
```

Check status:

```
sudo ufw status
```

---

## Fail2Ban

Install:

```
sudo apt install fail2ban
```

Check service:

```
sudo systemctl status fail2ban
```
