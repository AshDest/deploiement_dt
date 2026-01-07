# 📚 Technical Documentation: Disciple.Tools Deployment

---

## 📋 Table of Contents

1. [Overall Architecture](#-overall-architecture)
2. [Server 1: Disciple.Tools (Debian 11)](#-server-1--discipletools-debian-11)
3. [Server 2: PHP Forms (Ubuntu 24)](#-server-2--php-forms-ubuntu-24)
4. [Site-to-Site API Configuration](#-site-to-site-api-configuration)
5. [Security](#-security)
6. [Anti-Bot Protection (Turnstile)](#-anti-bot-protection-cloudflare-turnstile)
7. [Maintenance Commands](#-maintenance-commands)
8. [Troubleshooting](#-troubleshooting)

---

## 🏗️ Overall Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLOUDFLARE DNS                                │
│                        freedev.dev                                   │
└─────────────────────────────────────────────────────────────────────┘
                    │                           │
                    ▼                           ▼
┌─────────────────────────────┐   ┌─────────────────────────────┐
│  VPS 1 - DISCIPLE.TOOLS     │   │  VPS 2 - FORMS              │
│  dt.freedev.dev             │   │  forms.freedev.dev          │
│                             │   │                             │
│  OS: Debian 11              │   │  OS: Ubuntu 24.04           │
│  Web: Nginx                 │   │  Web: Nginx                 │
│  PHP: 8.2-FPM               │   │  PHP: 8.3-FPM               │
│  DB: MariaDB                │   │  SSL: Let's Encrypt         │
│  App: WordPress + DT Theme  │   │  App: PHP Forms             │
│  SSL: Let's Encrypt         │   │                             │
└─────────────────────────────┘   └─────────────────────────────┘
              ▲                               │
              │     Site-to-Site REST API     │
              └───────────────────────────────┘
```

---

## 🖥️ Server 1 : Disciple.Tools (Debian 11)

### Specifications

| Item | Value |
|------|-------|
| OS | Debian 11 (Bullseye) |
| RAM | Minimum 1 GB (2 GB recommended) |
| Disk | Minimum 20 GB |
| Domain | `dt.freedev.dev` |

### Full Installation

#### Step 1: System update

```bash
apt update && apt upgrade -y
apt install -y curl wget git unzip software-properties-common \
    apt-transport-https ca-certificates gnupg lsb-release
```

#### Step 2: Install Nginx

```bash
apt install nginx -y
systemctl start nginx
systemctl enable nginx
systemctl status nginx
```

**Check**: `http://SERVER_IP` → "Welcome to nginx!" page

#### Step 3: Install MariaDB

```bash
apt install mariadb-server mariadb-client -y
systemctl start mariadb
systemctl enable mariadb
```

**Secure the database**:

```bash
mysql_secure_installation
```

Recommended answers:
- Enter current password for root: `(Enter)`
- Switch to unix_socket authentication? `N`
- Change the root password? `Y` → set a strong password
- Remove anonymous users? `Y`
- Disallow root login remotely? `Y`
- Remove test database? `Y`
- Reload privilege tables? `Y`

**Create the database**:

```bash
mysql -u root -p
```

```sql
CREATE DATABASE discipletools CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dtuser'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON discipletools.* TO 'dtuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### Step 4: Install PHP 8.2

```bash
# Add Sury repository
curl -sSL https://packages.sury.org/php/README.txt | bash -x
apt update

# Install PHP and extensions
apt install -y php8.2-fpm php8.2-mysql php8.2-curl php8.2-gd \
    php8.2-intl php8.2-mbstring php8.2-soap php8.2-xml \
    php8.2-zip php8.2-imagick php8.2-bcmath

# Verify installation
php -v
systemctl status php8.2-fpm
```

**PHP configuration** (`/etc/php/8.2/fpm/php.ini`):

```ini
upload_max_filesize = 100M
post_max_size = 100M
memory_limit = 256M
max_execution_time = 300
max_input_vars = 5000
```

```bash
systemctl restart php8.2-fpm
```

#### Step 5: Install WordPress

```bash
cd /var/www
wget https://wordpress.org/latest.tar.gz
tar -xvzf latest.tar.gz
mv wordpress discipletools
rm latest.tar.gz
chown -R www-data:www-data /var/www/discipletools
chmod -R 755 /var/www/discipletools
```

#### Step 6: Configure WordPress

```bash
cd /var/www/discipletools
cp wp-config-sample.php wp-config.php
nano wp-config.php
```

**Database settings**:

```php
define( 'DB_NAME', 'discipletools' );
define( 'DB_USER', 'dtuser' );
define( 'DB_PASSWORD', 'STRONG_PASSWORD' );
define( 'DB_HOST', 'localhost' );
define( 'DB_CHARSET', 'utf8mb4' );
```

**Security keys** (generate at https://api.wordpress.org/secret-key/1.1/salt/)

**Recommended settings** (before `/* That's all, stop editing! */`):

```php
/* Disciple.Tools recommended settings */
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');

/* Disable file editor for security */
define('DISALLOW_FILE_EDIT', true);
```

#### Step 7: Nginx configuration

Create `/etc/nginx/sites-available/discipletools`:

```nginx
server {
    listen 80;
    server_name dt.freedev.dev;
    root /var/www/discipletools;
    index index.php index.html index.htm;

    client_max_body_size 100M;

    # Logs
    access_log /var/log/nginx/discipletools_access.log;
    error_log /var/log/nginx/discipletools_error.log;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_read_timeout 300;
    }

    # Security - block access to sensitive files
    location ~ /\.ht {
        deny all;
    }

    location ~ /\. {
        deny all;
    }

    location ~* /(?:uploads|files)/.*\.php$ {
        deny all;
    }

    location = /favicon.ico {
        log_not_found off;
        access_log off;
    }

    location = /robots.txt {
        log_not_found off;
        access_log off;
        allow all;
    }

    # Static file cache
    location ~* \.(css|gif|ico|jpeg|jpg|js|png|woff|woff2|ttf|svg|eot)$ {
        expires max;
        log_not_found off;
    }
}
```

**Enable the site**:

```bash
ln -s /etc/nginx/sites-available/discipletools /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
```

#### Step 8: DNS configuration (Cloudflare)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | dt | SERVER_IP | DNS only (gray) |

**Check**:

```bash
nslookup dt.freedev.dev
```

#### Step 9: SSL certificate (Let's Encrypt)

```bash
apt install certbot python3-certbot-nginx -y
certbot --nginx -d dt.freedev.dev
```

Answers:
- Email: your@email.com
- Terms: `Y`
- Share email: `N`
- HTTPS redirect: `2` (Redirect)

#### Step 10: Install Disciple.Tools theme

```bash
cd /var/www/discipletools/wp-content/themes
wget https://github.com/DiscipleTools/disciple-tools-theme/releases/latest/download/disciple-tools-theme.zip
unzip disciple-tools-theme.zip
rm disciple-tools-theme.zip
chown -R www-data:www-data disciple-tools-theme
```

#### Step 11: WordPress finalization

1. Go to `https://dt.freedev.dev`
2. Follow the WordPress install wizard
3. Activate the theme: **Appearance** → **Themes** → **Disciple.Tools** → **Activate**
4. Set permalinks: **Settings** → **Permalinks** → **Post name** → **Save**

```bash
systemctl reload nginx
```

---

## 🖥️ Server 2 : PHP Forms (Ubuntu 24)

### Specifications

| Item | Value |
|------|-------|
| OS | Ubuntu 24.04 LTS |
| RAM | Minimum 512 MB |
| Disk | Minimum 10 GB |
| Domain | `forms.freedev.dev` |

### Full Installation

#### Step 1: System update

```bash
apt update && apt upgrade -y
```

#### Step 2: Install Nginx

```bash
apt install nginx -y
systemctl start nginx
systemctl enable nginx
```

#### Step 3: Install PHP 8.3

```bash
apt install php8.3-fpm php8.3-curl php8.3-mbstring php8.3-xml -y
systemctl start php8.3-fpm
systemctl enable php8.3-fpm
```

#### Step 4: Create site folder

```bash
mkdir -p /var/www/formulaires
```

#### Step 5: Nginx configuration

Create `/etc/nginx/sites-available/formulaires`:

```nginx
server {
    listen 80;
    server_name forms.freedev.dev;
    root /var/www/formulaires;
    index index.php;

    # Logs
    access_log /var/log/nginx/formulaires_access.log;
    error_log /var/log/nginx/formulaires_error.log;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # SECURITY: block direct access to config.php
    location ~ /config\.php$ {
        deny all;
        return 404;
    }

    # Block hidden files
    location ~ /\. {
        deny all;
    }
}
```

**Enable the site**:

```bash
ln -s /etc/nginx/sites-available/formulaires /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
```

#### Step 6: DNS configuration (Cloudflare)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | forms | SERVER_IP | DNS only (gray) |

#### Step 7: SSL certificate

```bash
apt install certbot python3-certbot-nginx -y
certbot --nginx -d forms.freedev.dev
```

#### Step 8: Deploy PHP files

Required files:
- `config.php` - API configuration
- `DiscipleToolsAPI.php` - API client class
- `AntiBot.php` - Turnstile protection
- `index.php` - Contact form
- `weekly-report.php` - Weekly report
- `inscription-etudiant.php` - Education signup

#### Step 9: Permissions

```bash
chown -R www-data:www-data /var/www/formulaires
chmod -R 755 /var/www/formulaires
chmod 640 /var/www/formulaires/config.php
```

---

## 🔗 Site-to-Site API Configuration

### How it works

Site-to-Site authentication lets external apps talk to the Disciple.Tools API securely.

```
┌─────────────────┐          ┌─────────────────┐
│  PHP Form       │          │  Disciple.Tools │
│                 │          │                 │
│  1. Generates   │          │                 │
│     the token   │──────────│  2. Validates   │
│                 │  HTTPS   │     the token   │
│                 │◄─────────│                 │
│  4. Processes   │          │  3. Responds    │
│     response    │          │     (JSON)      │
└─────────────────┘          └─────────────────┘
```

### Configure in Disciple.Tools

1. Sign in at `https://dt.freedev.dev/wp-admin`
2. Go to **Settings (DT)** → **Site Links**
3. Click **Add New**
4. Configure:

| Field | Value |
|-------|-------|
| Site 1 | `dt.freedev.dev` |
| Site 2 | `forms.freedev.dev` |
| DT Site | "No, connection for a non-Disciple Tools system" |
| Connection Type | "Contact Transfer Receiving Only" |

5. **Copy the generated Token**
6. Click **Publish**

### Form configuration (`config.php`)

```php
<?php
return [
    // Site-to-Site token (copied from DT)
    'token' => 'TOKEN_HERE',
    
    // Domains (NO https://, NO trailing slash)
    'dt_domain' => 'dt.freedev.dev',
    'form_domain' => 'forms.freedev.dev',
    
    // Optional configuration
    'default_assigned_to' => null,
    'default_source' => 'web_form',
    'debug' => false,
    
    // Cloudflare Turnstile
    'turnstile_site_key' => 'YOUR_SITE_KEY',
    'turnstile_secret_key' => 'YOUR_SECRET_KEY',
    'turnstile_theme' => 'light',
];
```

### Transfer token calculation

The transfer token is recalculated every hour for security:

```php
// Algorithm
$site_key = md5($token . $site1 . $site2);
$date_hour = gmdate('Y-m-dH');  // Format: 2024-12-1510
$transfer_token = md5($site_key . $date_hour);
```

⚠️ **Important**: Both servers must share the same UTC time!

```bash
# Check UTC time
date -u

# Sync time
timedatectl set-ntp true
systemctl restart systemd-timesyncd
```

---

## 🔒 Security

### Implemented measures

#### 1. Protect sensitive files (Nginx)

```nginx
# Block config.php
location ~ /config\.php$ {
    deny all;
    return 404;
}

# Block hidden files
location ~ /\. {
    deny all;
}

# Block PHP execution in uploads
location ~* /(?:uploads|files)/.*\.php$ {
    deny all;
}
```

#### 2. Hardened WordPress configuration

```php
// wp-config.php

// Disable file editor
define('DISALLOW_FILE_EDIT', true);

// Memory limits
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');

// Debug mode off in production
define('WP_DEBUG', false);
```

#### 3. File permissions

```bash
# Disciple.Tools
chown -R www-data:www-data /var/www/discipletools
chmod -R 755 /var/www/discipletools
chmod 600 /var/www/discipletools/wp-config.php

# Forms
chown -R www-data:www-data /var/www/formulaires
chmod -R 755 /var/www/formulaires
chmod 640 /var/www/formulaires/config.php
```

#### 4. Secured MariaDB

- Strong root password
- No remote root login
- No anonymous users
- Test database removed

#### 5. Mandatory SSL/TLS

- Let's Encrypt certificates
- Automatic HTTP → HTTPS redirect
- Automatic renewal via Certbot

#### 6. CSRF protection

All forms include a CSRF token:

```php
// Generation
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));

// Validation
if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die('Invalid CSRF token');
}
```

---

## 🤖 Anti-Bot Protection (Cloudflare Turnstile)

### Get the keys

1. Sign in at https://dash.cloudflare.com
2. Menu → **Turnstile** → **Add site**
3. Configure:
   - Site name: `DT Forms`
   - Domain: `forms.freedev.dev`
   - Widget Mode: `Managed`
4. Copy the generated keys

### Integration in forms

```php
// Initialization
$antibot = new AntiBot(
    $config['turnstile_site_key'],
    $config['turnstile_secret_key'],
    'light',
    'fr'
);

// In <head>
<?php echo $antibot->getScript(); ?>
<?php echo AntiBot::getStyles(); ?>

// In the form
<?= $antibot->renderWidget() ?>

// Server-side validation
$verification = $antibot->verify($_POST);
if (!$verification['success']) {
    // Block submission
}
```

### Protection layers

| Method | Description | User impact |
|--------|-------------|-------------|
| Turnstile | Cloudflare challenge | Automatic |
| Honeypot | Hidden trap field | Invisible |
| Timing | Minimum delay 2s | Invisible |
| CSRF | Session token | Invisible |

---

## 🔧 Maintenance Commands

### Restart services

```bash
# DT server (Debian 11)
systemctl restart nginx
systemctl restart php8.2-fpm
systemctl restart mariadb

# Forms server (Ubuntu 24)
systemctl restart nginx
systemctl restart php8.3-fpm
```

### Check services

```bash
systemctl status nginx
systemctl status php8.2-fpm   # or php8.3-fpm
systemctl status mariadb
```

### Tail logs

```bash
# Nginx - Disciple.Tools
tail -f /var/log/nginx/discipletools_error.log
tail -f /var/log/nginx/discipletools_access.log

# Nginx - Forms
tail -f /var/log/nginx/formulaires_error.log

# PHP-FPM
tail -f /var/log/php8.2-fpm.log

# WordPress (if enabled)
tail -f /var/www/discipletools/wp-content/debug.log
```

### SSL renewal

```bash
# Renewal test
certbot renew --dry-run

# Force renewal
certbot renew --force-renewal
```

### Database backup

```bash
# Export
mysqldump -u root -p discipletools > backup_dt_$(date +%Y%m%d).sql

# Import
mysql -u root -p discipletools < backup_dt_20241215.sql
```

### Update WordPress/DT Theme

Via the WordPress admin UI:
1. **Dashboard** → **Updates**
2. Update the Disciple.Tools theme

---

## 🛠️ Troubleshooting

### 502 Bad Gateway

```bash
# Check PHP-FPM
systemctl status php8.2-fpm

# Restart PHP-FPM
systemctl restart php8.2-fpm

# Check the socket
ls -la /var/run/php/php8.2-fpm.sock
```

### 403 Forbidden

```bash
# Check permissions
chown -R www-data:www-data /var/www/discipletools
chmod -R 755 /var/www/discipletools
```

### Database connection error

```bash
# Test MySQL connection
mysql -u dtuser -p discipletools

# Check wp-config.php
cat /var/www/discipletools/wp-config.php | grep DB_
```

### Invalid API token

1. Make sure domains match exactly (no https://)
2. Check UTC time on both servers (`date -u`)
3. Ensure the Site Link is published (not draft)
4. Copy the token again from DT

```bash
# Sync time
timedatectl set-ntp true
systemctl restart systemd-timesyncd
```

### SSL not working

```bash
# Check DNS points to the server
nslookup dt.freedev.dev

# Ensure Cloudflare proxy is GRAY (DNS only)

# Retry
certbot --nginx -d dt.freedev.dev
```

### WordPress white screen

```bash
# Enable debug
nano /var/www/discipletools/wp-config.php
```

Add:
```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

Then check:
```bash
tail -f /var/www/discipletools/wp-content/debug.log
```

---

## 📞 URLs and Endpoints

| Service | URL |
|---------|-----|
| Disciple.Tools | https://dt.freedev.dev |
| WordPress Admin | https://dt.freedev.dev/wp-admin |
| Contact form | https://forms.freedev.dev |

---

## 📄 Reference Configuration Files

### Disciple.Tools server structure

```
/var/www/discipletools/
├── wp-config.php           # WordPress configuration
├── wp-content/
│   ├── themes/
│   │   └── disciple-tools-theme/
│   ├── plugins/
│   └── uploads/
└── ...

/etc/nginx/sites-available/discipletools  # Nginx config
/etc/php/8.2/fpm/php.ini                  # PHP config
```

### Forms server structure

```
/var/www/formulaires/
├── config.php              # API & Turnstile configuration
├── DiscipleToolsAPI.php    # API client class
├── AntiBot.php             # Turnstile protection
├── index.php               # Contact form
├── weekly-report.php       # Weekly report
└── inscription-etudiant.php # Education signup

/etc/nginx/sites-available/formulaires    # Nginx config
```

---
