# ERPNext v16 + HRMS v16 Installation Guide

## Part 1 – Server Preparation, Dependencies & Bench Setup

**Platform**

* Ubuntu 24.04 LTS
* Frappe Framework v16
* ERPNext v16
* HRMS v16

---

# Table of Contents

1. Server Requirements
2. Update Ubuntu
3. Create Frappe User
4. Install Required Packages
5. Install Redis
6. Install MariaDB
7. Configure MariaDB
8. Install Node.js
9. Install Yarn
10. Install Python (UV)
11. Install Bench
12. Initialize Bench
13. Download ERPNext & HRMS

---

# 1. Server Requirements

Recommended VPS

| Resource | Recommended                     |
| -------- | ------------------------------- |
| Ubuntu   | 24.04 LTS                       |
| CPU      | 2 Cores                         |
| RAM      | 4 GB Minimum (8 GB Recommended) |
| Storage  | 40 GB SSD                       |
| Swap     | 2 GB                            |

Login as **root**.

---

# 2. Update Ubuntu

Update package information.

```bash
apt update
```

Upgrade installed packages.

```bash
apt upgrade -y
```

Configure pending packages.

```bash
dpkg --configure -a
```

(Optional) Set your timezone.

```bash
timedatectl set-timezone Asia/Kolkata
```

Verify:

```bash
date
```

---

# 3. Create the Frappe User

Create a dedicated Linux user.

```bash
adduser frappe
```

Add the user to the sudo group.

```bash
usermod -aG sudo frappe
```

Change ownership.

```bash
chown -R frappe:frappe /home/frappe
```

Login as the new user.

```bash
su - frappe
```

Verify.

```bash
whoami
```

Expected output

```
frappe
```

---

# 4. Install Required Packages

Install all required dependencies.

```bash
sudo apt install -y \
git \
curl \
wget \
build-essential \
software-properties-common \
pkg-config \
python3-dev \
python3-pip \
python3-setuptools \
python3-venv \
libmariadb-dev \
libffi-dev \
libssl-dev \
xvfb \
libfontconfig \
nginx \
supervisor \
net-tools \
ca-certificates
```

Verify Git.

```bash
git --version
```

Verify Curl.

```bash
curl --version
```

---

# 5. Install Redis

Redis is required for caching and background workers.

Install Redis.

```bash
sudo apt install redis-server -y
```

Enable Redis.

```bash
sudo systemctl enable redis-server
```

Start Redis.

```bash
sudo systemctl start redis-server
```

Verify.

```bash
sudo systemctl status redis-server
```

Expected

```
active (running)
```

---

# 6. Install MariaDB

Frappe v16 requires MariaDB 11.8 or later. ([Frappe Docs][1])

Install the server.

```bash
sudo apt install mariadb-server mariadb-client -y
```

Verify.

```bash
mariadb --version
```

Enable MariaDB.

```bash
sudo systemctl enable mariadb
```

Start MariaDB.

```bash
sudo systemctl start mariadb
```

Check status.

```bash
sudo systemctl status mariadb
```

---

# 7. Secure MariaDB

Run the secure installation.

```bash
sudo mariadb-secure-installation
```

Recommended answers

```
Enter current password : Press Enter

Switch to unix_socket authentication?
Y

Change root password?
Y

New Password:
root123

Remove anonymous users?
Y

Disallow root login remotely?
N

Remove test database?
Y

Reload privilege tables?
Y
```

---

## Configure UTF8MB4

Open MariaDB configuration.

```bash
sudo nano /etc/mysql/my.cnf
```

Append:

```ini
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci

[mysql]
default-character-set = utf8mb4
```

Save.

Restart MariaDB.

```bash
sudo systemctl restart mariadb
```

---

## Verify Root Login

```bash
sudo mariadb
```

Set root password if needed.

```sql
ALTER USER 'root'@'localhost'
IDENTIFIED BY 'root123';

FLUSH PRIVILEGES;
EXIT;
```

---

# 8. Install Node.js 24

Install NVM.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Reload shell.

```bash
export NVM_DIR="$HOME/.nvm"

[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"

[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"
```

Install Node.js 24.

```bash
nvm install 24
```

Use it.

```bash
nvm use 24
```

Verify.

```bash
node -v
npm -v
```

Expected

```
v24.x.x
```

---

# 9. Install Yarn

```bash
npm install -g yarn
```

Verify.

```bash
yarn -v
```

---

# 10. Install Python 3.14 using UV

Install UV.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Reload environment.

```bash
source ~/.local/bin/env
```

Install Python.

```bash
uv python install 3.14 --default
```

Verify.

```bash
python3 --version
```

Verify UV.

```bash
uv --version
```

---

# 11. Install Bench

Install Bench CLI.

```bash
uv tool install frappe-bench
```

Add Bench to your PATH if needed.

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify.

```bash
bench --version
```

---

# 12. Initialize Bench

Create the Bench directory.

```bash
bench init my-bench --frappe-branch version-16
```

Go inside it.

```bash
cd ~/my-bench
```

Verify directory structure.

```bash
ls
```

Expected

```
apps
config
env
logs
patches.txt
Procfile
sites
```

---

# 13. Download ERPNext

```bash
bench get-app erpnext https://github.com/frappe/erpnext.git --branch version-16
```

---

# 14. Download HRMS

```bash
bench get-app hrms https://github.com/frappe/hrms.git --branch version-16
```

Verify installed apps.

```bash
ls apps
```

Expected

```
frappe
erpnext
hrms
```

---
# ERPNext v16 + HRMS v16 Installation Guide Next Half

# Part 2 – Site Creation, Production Setup, SSL & Maintenance

> **Continuation of Part 1**

This section covers:

1. Creating a Site
2. Installing ERPNext
3. Installing HRMS
4. Scheduler
5. Redis Configuration
6. Development Mode
7. Production Deployment
8. Nginx
9. Supervisor
10. SSL (Let's Encrypt)
11. Domain Configuration
12. Firewall
13. Useful Bench Commands
14. Backup & Restore
15. Updating ERPNext
16. Troubleshooting

The steps below follow the current Bench production workflow and official production deployment recommendations. ([Frappe Docs][1])

---

# 15. Create a New Site

Move to your bench.

```bash
cd ~/my-bench
```

Create a new site.

```bash
bench new-site hrms.local \
    --db-root-username root \
    --db-root-password root123 \
    --admin-password admin
```

Example

| Option                 | Value      |
| ---------------------- | ---------- |
| Site Name              | hrms.local |
| Database Root          | root       |
| Database Password      | root123    |
| Administrator Password | admin      |

---

## Verify

```bash
ls sites
```

Expected

```
assets
common_site_config.json
currentsite.txt
hrms.local
```

---

# 16. Set Default Site

```bash
bench use hrms.local
```

Verify

```bash
cat sites/currentsite.txt
```

Expected

```
hrms.local
```

---

# 17. Install ERPNext

Install ERPNext.

```bash
bench --site hrms.local install-app erpnext
```

Expected

```
Installing erpnext...
Success
```

---

# 18. Install HRMS

```bash
bench --site hrms.local install-app hrms
```

---

## Verify Installed Apps

```bash
bench --site hrms.local list-apps
```

Expected

```
frappe
erpnext
hrms
```

---

# 19. Enable Scheduler

The scheduler is required for background jobs such as emails, notifications, payroll, and scheduled tasks.

Enable it.

```bash
bench --site hrms.local enable-scheduler
```

Disable maintenance mode.

```bash
bench --site hrms.local set-maintenance-mode off
```

Verify.

```bash
bench --site hrms.local doctor
```

---

# 20. Configure Redis

Generate Redis configuration.

```bash
bench setup redis
```

Restart Redis.

```bash
sudo systemctl restart redis-server
```

Verify Redis.

```bash
redis-cli ping
```

Expected

```
PONG
```

Bench can regenerate Redis, NGINX, Supervisor, and other service configuration files through its setup commands. ([Frappe Docs][2])

---

# 21. Start Development Server

Development only.

```bash
bench build
bench start
```

Open

```
http://SERVER-IP:8000
```

or

```
http://localhost:8000
```

Login

```
Username : Administrator
Password : admin
```

Stop

```
CTRL + C
```

---

[4]: https://docs.frappe.io/framework/user/en/production-setup?utm_source=chatgpt.com "Production Setup"
