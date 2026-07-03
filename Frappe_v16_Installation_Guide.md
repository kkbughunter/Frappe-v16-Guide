# ERPNext + HRMS v16 Installation Guide (Ubuntu)

This document explains how to install **Frappe Framework v16**, **ERPNext v16**, and **HRMS v16** on an Ubuntu server.

---

# Prerequisites

* Ubuntu 24.04 LTS (Recommended)
* Root or sudo access
* Minimum:

  * 4 GB RAM
  * 2 CPU Cores
  * 40 GB Storage

---

# Step 1 - Create a Frappe User

Create a dedicated Linux user for Frappe.

```bash
adduser frappe
```

Add the user to the sudo group.

```bash
usermod -aG sudo frappe
```

Go to the user's home directory.

```bash
cd /home/frappe
```

Give ownership of the directory to the frappe user.

```bash
chown -R frappe:frappe /home/frappe
```

Login as the frappe user.

```bash
su - frappe
```

---

# Step 2 - Configure Pending Packages

If any package installation was interrupted, configure them.
```bash
sudo apt install mariadb-server mariadb-client galera-4
```
```bash
sudo dpkg --configure -a
```

Update package lists.

```bash
sudo apt update
```

---

# Step 3 - Secure MariaDB

Run the MariaDB secure installation wizard.

```bash
sudo mariadb-secure-installation
```

Recommended options:

```
Switch to unix_socket authentication? N
Change root password? Y
Remove anonymous users? Y
Disallow root login remotely? Y
Remove test database? Y
Reload privilege tables? Y
```

---

# Step 4 - Install Required Packages

Install graphical libraries required for PDF generation.

```bash
sudo apt install xvfb libfontconfig -y
```

---

# Step 5 - Install Node Version Manager (NVM)

Install NVM.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Load NVM.

```bash
export NVM_DIR="$HOME/.nvm"

[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"

[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"
```

Install Node.js v24.

```bash
nvm install 24
```

Verify.

```bash
node -v
npm -v
```

---

# Step 6 - Install Yarn

Install Yarn globally.

```bash
npm install -g yarn
```

Verify.

```bash
yarn -v
```

---

# Step 7 - Install UV (Python Manager)

Install UV.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Load the environment.

```bash
source $HOME/.local/bin/env
```

Install Python 3.14.

```bash
uv python install 3.14 --default
```

Verify.

```bash
python3 --version
```

---

# Step 8 - Install Frappe Bench

Install Bench CLI.

```bash
uv tool install frappe-bench
```

Verify installation.

```bash
bench --version
```

---

# Step 9 - Initialize a Bench

Create a new bench with Frappe Version 16.

```bash
bench init my-bench --frappe-branch version-16
```

Move into the bench directory.

```bash
cd ~/my-bench
```

---

# Step 10 - Download ERPNext

Download ERPNext Version 16.

```bash
bench get-app erpnext https://github.com/frappe/erpnext.git --branch version-16
```

---

# Step 11 - Download HRMS

Download HRMS Version 16.

```bash
bench get-app hrms https://github.com/frappe/hrms.git --branch version-16
```

---

# Step 12 - Configure MariaDB Root Password

Open MariaDB.

```bash
sudo mariadb
```

Inside MariaDB:

```sql
ALTER USER 'root'@'localhost'
IDENTIFIED BY 'root123';

FLUSH PRIVILEGES;

EXIT;
```

> Replace `root123` with a secure password in production.

---

# Step 13 - Create a New Site

Create the Frappe site.

```bash
bench new-site hrms.local \
    --db-root-username root \
    --db-root-password root123 \
    --admin-password admin
```

Example:

* Site Name: `hrms.local`
* Administrator Password: `admin`

---

# Step 14 - Install ERPNext

Install ERPNext.

```bash
bench --site hrms.local install-app erpnext
```

---

# Step 15 - Install HRMS

Install HRMS.

```bash
bench --site hrms.local install-app hrms
```

---

# Step 16 - Enable Scheduler

Enable background jobs.

```bash
bench --site hrms.local enable-scheduler
```

---

# Step 17 - Start Redis

Ensure Redis is running.

```bash
sudo systemctl start redis-server
```

Configure Bench to use Redis.

```bash
bench setup redis
```

---

# Step 18 - Verify Installed Apps

List installed applications.

```bash
bench --site hrms.local list-apps
```

Expected output:

```
frappe
erpnext
hrms
```

---

# Step 19 - Start Development Server

Run the development server.

```bash
bench start
```

You should see output similar to:

```
web.1
socketio.1
redis_cache.1
redis_queue.1
watch.1
schedule.1
worker.1
```

---

# Login Credentials

Open your browser:

```
http://localhost:8000
```

or

```
http://<Server-IP>:8000
```

Login using:

| Field    | Value         |
| -------- | ------------- |
| Username | Administrator |
| Password | admin         |

---

# Useful Bench Commands

### Start Development Server

```bash
bench start
```

### Stop Bench

Press:

```
CTRL + C
```

### List Installed Apps

```bash
bench --site hrms.local list-apps
```

### Open Bench Console

```bash
bench console
```

### Migrate Database

```bash
bench --site hrms.local migrate
```

### Clear Cache

```bash
bench --site hrms.local clear-cache
```

### Restart Bench

```bash
bench restart
```

### Backup Site

```bash
bench --site hrms.local backup
```

### Restore Backup

```bash
bench --site hrms.local restore /path/to/backup.sql.gz
```

---

# Directory Structure

```
my-bench/
│
├── apps/
│   ├── frappe
│   ├── erpnext
│   └── hrms
│
├── sites/
│   ├── hrms.local
│   └── assets
│
├── logs/
│
├── config/
│
└── Procfile
```

---

# Notes

* Replace `root123` and `admin` with strong passwords before deploying to production.
* `bench start` is intended for development only. For production, configure Bench using `bench setup production` with a reverse proxy such as Nginx and a process manager such as Supervisor or systemd.
* If you plan to use a public domain (for example, `hrms.devnadal.in.net`), configure DNS, Nginx, and SSL certificates after verifying the local installation is working.
