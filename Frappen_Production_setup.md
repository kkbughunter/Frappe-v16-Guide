
# 22. Configure DNS

Before enabling SSL or Production mode, point your domain.

Example

```
hrms.example.com
```

Create an **A Record**

```
Type : A

Host : hrms

Value : YOUR_SERVER_IP
```

Wait until DNS propagates.

Verify

```bash
ping hrms.example.com
```

---

# 23. Add Domain to Site

```bash
bench setup add-domain hrms.example.com
```

Map the domain.

```bash
bench --site hrms.local add-domain hrms.example.com
```

Verify.

```bash
bench --site hrms.local list-apps
```

Bench provides commands to add, remove, and synchronize domains for sites. ([Frappe Docs][3])

---

# 24. Production Setup

Development (`bench start`) is **not** recommended for production. Bench can automatically configure NGINX and Supervisor.

Run

```bash
sudo bench setup production frappe
```

or, if your environment requires preserving the Bench path:

```bash
sudo -E env PATH="$PATH" bench setup production frappe
```

This command configures:

* NGINX
* Supervisor
* Fail2Ban (where supported)
* Production services
* Automatic process management

([Frappe Docs][1])

---

# 25. Supervisor

Check status.

```bash
sudo supervisorctl status
```

Expected

```
RUNNING
```

Restart all processes.

```bash
sudo supervisorctl restart all
```

Reload configuration.

```bash
sudo supervisorctl reread
sudo supervisorctl update
```

---

# 26. NGINX

Generate configuration.

```bash
bench setup nginx
```

Test configuration.

```bash
sudo nginx -t
```

Reload.

```bash
sudo systemctl reload nginx
```

Restart.

```bash
sudo systemctl restart nginx
```

Bench generates NGINX configuration files that can be linked into the system NGINX configuration if you choose a manual setup instead of the automated production command. ([Frappe Docs][1])

---

# 27. Open Firewall

```bash
sudo ufw allow OpenSSH
```

```bash
sudo ufw allow 80
```

```bash
sudo ufw allow 443
```

Enable firewall.

```bash
sudo ufw enable
```

Verify.

```bash
sudo ufw status
```

Expected

```
22
80
443
```

---

# 28. Install SSL

Install Certbot.

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Generate SSL.

```bash
sudo certbot --nginx
```

or

```bash
sudo certbot --nginx -d hrms.example.com
```

Verify.

```
https://hrms.example.com
```

Bench also includes a helper command to configure Let's Encrypt certificates after production setup. ([Frappe Docs][3])

---

# 29. Bench Commands

## Start Development

```bash
bench start
```

---

## Stop

```
CTRL+C
```

---

## Restart

```bash
bench restart
```

---

## Migrate

```bash
bench --site hrms.local migrate
```

---

## Clear Cache

```bash
bench --site hrms.local clear-cache
```

---

## Clear Website Cache

```bash
bench --site hrms.local clear-website-cache
```

---

## Console

```bash
bench console
```

---

## Execute Python

```bash
bench execute app.module.function
```

---

## Build Assets

```bash
bench build
```

---

## Update Requirements

```bash
bench setup requirements
```

---

## List Apps

```bash
bench --site hrms.local list-apps
```

---

## Doctor

```bash
bench doctor
```

---

# 30. Backup

Create backup.

```bash
bench --site hrms.local backup
```

Files stored in

```
sites/hrms.local/private/backups
```

---

# 31. Restore Backup

```bash
bench --site hrms.local restore backup.sql.gz
```

Restore files.

```bash
bench --site hrms.local restore-file backup-files.tar
```

---

# 32. Updating ERPNext

Update applications.

```bash
bench update
```

Update only Git repositories.

```bash
bench update --pull
```

Apply database patches.

```bash
bench update --patch
```

Build assets.

```bash
bench update --build
```

Bench provides granular update options for applications, patches, assets, Bench itself, and dependencies. ([Frappe Docs][4])

---

# 33. Logs

Bench logs.

```bash
ls logs
```

Watch all logs.

```bash
tail -f logs/*.log
```

Supervisor.

```bash
sudo journalctl -u supervisor -f
```

NGINX.

```bash
sudo tail -f /var/log/nginx/error.log
```

MariaDB.

```bash
sudo journalctl -u mariadb -f
```

Redis.

```bash
sudo journalctl -u redis-server -f
```

---

# 34. Common Troubleshooting

### Redis not running

```bash
sudo systemctl restart redis-server
```

### MariaDB not running

```bash
sudo systemctl restart mariadb
```

### NGINX syntax check

```bash
sudo nginx -t
```

### Supervisor status

```bash
sudo supervisorctl status
```

### Rebuild assets

```bash
bench build
```

### Run database migrations

```bash
bench --site hrms.local migrate
```

### Clear cache

```bash
bench --site hrms.local clear-cache
```

### Verify Bench configuration

```bash
bench doctor
```

---

# 35. Directory Structure

```
my-bench/

├── apps/
│   ├── frappe
│   ├── erpnext
│   └── hrms
│
├── sites/
│   ├── hrms.local
│   ├── assets
│   └── common_site_config.json
│
├── config/
│
├── env/
│
├── logs/
│
├── patches.txt
│
└── Procfile
```

---

# 36. Default Login

```
URL:
http://SERVER-IP:8000
```

or

```
https://hrms.example.com
```

```
Username : Administrator

Password : admin
```

---

# Installation Complete

Your ERPNext v16 + HRMS v16 installation is now ready for development or production use. For production deployments, keep the site updated with `bench update`, schedule regular backups, monitor Supervisor and NGINX services, and secure the server with a firewall and HTTPS. The official Frappe documentation also notes that containerized deployments (Docker) are the recommended production approach for many environments, though Bench-based installations remain fully supported. ([Frappe Docs][1])

[1]: https://docs.frappe.io/framework/user/en/bench/guides/setup-production?utm_source=chatgpt.com "Setup Production"
[2]: https://docs.frappe.io/framework-copy/bench/overview?utm_source=chatgpt.com "Overview"
[3]: https://docs.frappe.io/framework/user/en/bench/bench-commands?utm_source=chatgpt.com "Bench Commands"
