# 📚 Documentation Technique : Déploiement Disciple.Tools

---

## 📋 Table des Matières

1. [Architecture Globale](#-architecture-globale)
2. [Serveur 1 : Disciple.Tools (Debian 11)](#-serveur-1--discipletools-debian-11)
3. [Serveur 2 : Formulaires PHP (Ubuntu 24)](#-serveur-2--formulaires-php-ubuntu-24)
4. [Configuration Site-to-Site API](#-configuration-site-to-site-api)
5. [Sécurité](#-sécurité)
6. [Protection Anti-Bot (Turnstile)](#-protection-anti-bot-cloudflare-turnstile)
7. [Commandes de Maintenance](#-commandes-de-maintenance)
8. [Dépannage](#-dépannage)

---

## 🏗️ Architecture Globale

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLOUDFLARE DNS                                │
│                        freedev.dev                                   │
└─────────────────────────────────────────────────────────────────────┘
                    │                           │
                    ▼                           ▼
┌─────────────────────────────┐   ┌─────────────────────────────┐
│  VPS 1 - DISCIPLE.TOOLS     │   │  VPS 2 - FORMULAIRES        │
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
              │     API REST Site-to-Site     │
              └───────────────────────────────┘
```

---

## 🖥️ Serveur 1 : Disciple.Tools (Debian 11)

### Spécifications

| Élément | Valeur |
|---------|--------|
| OS | Debian 11 (Bullseye) |
| RAM | Minimum 1 GB (recommandé 2 GB) |
| Disque | Minimum 20 GB |
| Domaine | `dt.freedev.dev` |

### Installation Complète

#### Étape 1 : Mise à jour système

```bash
apt update && apt upgrade -y
apt install -y curl wget git unzip software-properties-common \
    apt-transport-https ca-certificates gnupg lsb-release
```

#### Étape 2 : Installation Nginx

```bash
apt install nginx -y
systemctl start nginx
systemctl enable nginx
systemctl status nginx
```

**Vérification** : `http://IP_SERVEUR` → Page "Welcome to nginx!"

#### Étape 3 : Installation MariaDB

```bash
apt install mariadb-server mariadb-client -y
systemctl start mariadb
systemctl enable mariadb
```

**Sécurisation de la base de données** :

```bash
mysql_secure_installation
```

Réponses recommandées :
- Enter current password for root: `(Enter)`
- Switch to unix_socket authentication? `N`
- Change the root password? `Y` → Définir un mot de passe fort
- Remove anonymous users? `Y`
- Disallow root login remotely? `Y`
- Remove test database? `Y`
- Reload privilege tables? `Y`

**Création de la base de données** :

```bash
mysql -u root -p
```

```sql
CREATE DATABASE discipletools CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dtuser'@'localhost' IDENTIFIED BY 'MOT_DE_PASSE_SECURISE';
GRANT ALL PRIVILEGES ON discipletools.* TO 'dtuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### Étape 4 : Installation PHP 8.2

```bash
# Ajouter le repository Sury
curl -sSL https://packages.sury.org/php/README.txt | bash -x
apt update

# Installer PHP et extensions
apt install -y php8.2-fpm php8.2-mysql php8.2-curl php8.2-gd \
    php8.2-intl php8.2-mbstring php8.2-soap php8.2-xml \
    php8.2-zip php8.2-imagick php8.2-bcmath

# Vérifier l'installation
php -v
systemctl status php8.2-fpm
```

**Configuration PHP** (`/etc/php/8.2/fpm/php.ini`) :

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

#### Étape 5 : Installation WordPress

```bash
cd /var/www
wget https://wordpress.org/latest.tar.gz
tar -xvzf latest.tar.gz
mv wordpress discipletools
rm latest.tar.gz
chown -R www-data:www-data /var/www/discipletools
chmod -R 755 /var/www/discipletools
```

#### Étape 6 : Configuration WordPress

```bash
cd /var/www/discipletools
cp wp-config-sample.php wp-config.php
nano wp-config.php
```

**Paramètres de base de données** :

```php
define( 'DB_NAME', 'discipletools' );
define( 'DB_USER', 'dtuser' );
define( 'DB_PASSWORD', 'MOT_DE_PASSE_SECURISE' );
define( 'DB_HOST', 'localhost' );
define( 'DB_CHARSET', 'utf8mb4' );
```

**Clés de sécurité** (générer sur https://api.wordpress.org/secret-key/1.1/salt/)

**Paramètres recommandés** (avant `/* That's all, stop editing! */`) :

```php
/* Disciple.Tools recommended settings */
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');

/* Désactiver l'éditeur de fichiers pour la sécurité */
define('DISALLOW_FILE_EDIT', true);
```

#### Étape 7 : Configuration Nginx

Créer `/etc/nginx/sites-available/discipletools` :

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

    # Sécurité - bloquer l'accès aux fichiers sensibles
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

    # Cache des fichiers statiques
    location ~* \.(css|gif|ico|jpeg|jpg|js|png|woff|woff2|ttf|svg|eot)$ {
        expires max;
        log_not_found off;
    }
}
```

**Activer le site** :

```bash
ln -s /etc/nginx/sites-available/discipletools /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
```

#### Étape 8 : Configuration DNS (Cloudflare)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | dt | IP_SERVEUR | DNS only (gris) |

**Vérification** :

```bash
nslookup dt.freedev.dev
```

#### Étape 9 : Certificat SSL (Let's Encrypt)

```bash
apt install certbot python3-certbot-nginx -y
certbot --nginx -d dt.freedev.dev
```

Réponses :
- Email : votre@email.com
- Termes : `Y`
- Partager email : `N`
- Redirection HTTPS : `2` (Redirect)

#### Étape 10 : Installation du thème Disciple.Tools

```bash
cd /var/www/discipletools/wp-content/themes
wget https://github.com/DiscipleTools/disciple-tools-theme/releases/latest/download/disciple-tools-theme.zip
unzip disciple-tools-theme.zip
rm disciple-tools-theme.zip
chown -R www-data:www-data disciple-tools-theme
```

#### Étape 11 : Finalisation WordPress

1. Accéder à `https://dt.freedev.dev`
2. Suivre l'assistant d'installation WordPress
3. Activer le thème : **Appearance** → **Themes** → **Disciple.Tools** → **Activate**
4. Configurer les permalinks : **Settings** → **Permalinks** → **Post name** → **Save**

```bash
systemctl reload nginx
```

---

## 🖥️ Serveur 2 : Formulaires PHP (Ubuntu 24)

### Spécifications

| Élément | Valeur |
|---------|--------|
| OS | Ubuntu 24.04 LTS |
| RAM | Minimum 512 MB |
| Disque | Minimum 10 GB |
| Domaine | `forms.freedev.dev` |

### Installation Complète

#### Étape 1 : Mise à jour système

```bash
apt update && apt upgrade -y
```

#### Étape 2 : Installation Nginx

```bash
apt install nginx -y
systemctl start nginx
systemctl enable nginx
```

#### Étape 3 : Installation PHP 8.3

```bash
apt install php8.3-fpm php8.3-curl php8.3-mbstring php8.3-xml -y
systemctl start php8.3-fpm
systemctl enable php8.3-fpm
```

#### Étape 4 : Création du dossier site

```bash
mkdir -p /var/www/formulaires
```

#### Étape 5 : Configuration Nginx

Créer `/etc/nginx/sites-available/formulaires` :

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

    # SÉCURITÉ: bloquer l'accès direct à config.php
    location ~ /config\.php$ {
        deny all;
        return 404;
    }

    # Bloquer les fichiers cachés
    location ~ /\. {
        deny all;
    }
}
```

**Activer le site** :

```bash
ln -s /etc/nginx/sites-available/formulaires /etc/nginx/sites-enabled/
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
```

#### Étape 6 : Configuration DNS (Cloudflare)

| Type | Name | Content | Proxy |
|------|------|---------|-------|
| A | forms | IP_SERVEUR | DNS only (gris) |

#### Étape 7 : Certificat SSL

```bash
apt install certbot python3-certbot-nginx -y
certbot --nginx -d forms.freedev.dev
```

#### Étape 8 : Déploiement des fichiers PHP

Les fichiers nécessaires :
- `config.php` - Configuration API
- `DiscipleToolsAPI.php` - Classe client API
- `AntiBot.php` - Protection Turnstile
- `index.php` - Formulaire de contact
- `weekly-report.php` - Rapport hebdomadaire
- `inscription-etudiant.php` - Inscription éducation

#### Étape 9 : Permissions

```bash
chown -R www-data:www-data /var/www/formulaires
chmod -R 755 /var/www/formulaires
chmod 640 /var/www/formulaires/config.php
```

---

## 🔗 Configuration Site-to-Site API

### Principe de fonctionnement

L'authentification Site-to-Site permet à des applications externes de communiquer avec l'API Disciple.Tools de manière sécurisée.

```
┌─────────────────┐          ┌─────────────────┐
│  Formulaire     │          │  Disciple.Tools │
│  PHP            │          │                 │
│                 │          │                 │
│  1. Génère le   │          │                 │
│     token       │──────────│  2. Valide le   │
│                 │  HTTPS   │     token       │
│                 │◄─────────│                 │
│  4. Traite la   │          │  3. Répond      │
│     réponse     │          │     (JSON)      │
└─────────────────┘          └─────────────────┘
```

### Configuration dans Disciple.Tools

1. Connectez-vous à `https://dt.freedev.dev/wp-admin`
2. Allez dans **Settings (DT)** → **Site Links**
3. Cliquez **Add New**
4. Configurez :

| Champ | Valeur |
|-------|--------|
| Site 1 | `dt.freedev.dev` |
| Site 2 | `forms.freedev.dev` |
| DT Site | "No, connection for a non-Disciple Tools system" |
| Connection Type | "Contact Transfer Receiving Only" |

5. **Copiez le Token** généré
6. Cliquez **Publish**

### Configuration du formulaire (`config.php`)

```php
<?php
return [
    // Token Site-to-Site (copié depuis DT)
    'token' => 'LE_TOKEN_ICI',
    
    // Domaines (SANS https://, SANS slash final)
    'dt_domain' => 'dt.freedev.dev',
    'form_domain' => 'forms.freedev.dev',
    
    // Configuration optionnelle
    'default_assigned_to' => null,
    'default_source' => 'web_form',
    'debug' => false,
    
    // Cloudflare Turnstile
    'turnstile_site_key' => 'VOTRE_SITE_KEY',
    'turnstile_secret_key' => 'VOTRE_SECRET_KEY',
    'turnstile_theme' => 'light',
];
```

### Calcul du Token de Transfert

Le token de transfert est recalculé chaque heure pour la sécurité :

```php
// Algorithme
$site_key = md5($token . $site1 . $site2);
$date_hour = gmdate('Y-m-dH');  // Format: 2024-12-1510
$transfer_token = md5($site_key . $date_hour);
```

⚠️ **Important** : Les deux serveurs doivent avoir la même heure UTC !

```bash
# Vérifier l'heure UTC
date -u

# Synchroniser l'heure
timedatectl set-ntp true
systemctl restart systemd-timesyncd
```

---

## 🔒 Sécurité

### Mesures Implémentées

#### 1. Protection des fichiers sensibles (Nginx)

```nginx
# Bloquer config.php
location ~ /config\.php$ {
    deny all;
    return 404;
}

# Bloquer les fichiers cachés
location ~ /\. {
    deny all;
}

# Bloquer l'exécution PHP dans uploads
location ~* /(?:uploads|files)/.*\.php$ {
    deny all;
}
```

#### 2. Configuration WordPress sécurisée

```php
// wp-config.php

// Désactiver l'éditeur de fichiers
define('DISALLOW_FILE_EDIT', true);

// Limites mémoire
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');

// Mode debug désactivé en production
define('WP_DEBUG', false);
```

#### 3. Permissions fichiers

```bash
# Disciple.Tools
chown -R www-data:www-data /var/www/discipletools
chmod -R 755 /var/www/discipletools
chmod 600 /var/www/discipletools/wp-config.php

# Formulaires
chown -R www-data:www-data /var/www/formulaires
chmod -R 755 /var/www/formulaires
chmod 640 /var/www/formulaires/config.php
```

#### 4. MariaDB sécurisée

- Mot de passe root fort
- Pas de connexion root distante
- Pas d'utilisateurs anonymes
- Base de test supprimée

#### 5. SSL/TLS obligatoire

- Certificats Let's Encrypt
- Redirection automatique HTTP → HTTPS
- Renouvellement automatique via Certbot

#### 6. Protection CSRF

Tous les formulaires incluent un token CSRF :

```php
// Génération
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));

// Validation
if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die('Token CSRF invalide');
}
```

---

## 🤖 Protection Anti-Bot (Cloudflare Turnstile)

### Obtention des clés

1. Connectez-vous sur https://dash.cloudflare.com
2. Menu → **Turnstile** → **Add site**
3. Configurez :
   - Site name : `DT Forms`
   - Domain : `forms.freedev.dev`
   - Widget Mode : `Managed`
4. Copiez les clés générées

### Intégration dans les formulaires

```php
// Initialisation
$antibot = new AntiBot(
    $config['turnstile_site_key'],
    $config['turnstile_secret_key'],
    'light',
    'fr'
);

// Dans <head>
<?php echo $antibot->getScript(); ?>
<?php echo AntiBot::getStyles(); ?>

// Dans le formulaire
<?= $antibot->renderWidget() ?>

// Validation côté serveur
$verification = $antibot->verify($_POST);
if (!$verification['success']) {
    // Bloquer la soumission
}
```

### Couches de protection

| Méthode | Description | Impact utilisateur |
|---------|-------------|-------------------|
| Turnstile | Challenge Cloudflare | Automatique |
| Honeypot | Champ caché piège | Invisible |
| Timing | Délai minimum 2s | Invisible |
| CSRF | Token de session | Invisible |

---

## 🔧 Commandes de Maintenance

### Redémarrage des services

```bash
# Serveur DT (Debian 11)
systemctl restart nginx
systemctl restart php8.2-fpm
systemctl restart mariadb

# Serveur Formulaires (Ubuntu 24)
systemctl restart nginx
systemctl restart php8.3-fpm
```

### Vérification des services

```bash
systemctl status nginx
systemctl status php8.2-fpm   # ou php8.3-fpm
systemctl status mariadb
```

### Consultation des logs

```bash
# Nginx - Disciple.Tools
tail -f /var/log/nginx/discipletools_error.log
tail -f /var/log/nginx/discipletools_access.log

# Nginx - Formulaires
tail -f /var/log/nginx/formulaires_error.log

# PHP-FPM
tail -f /var/log/php8.2-fpm.log

# WordPress (si activé)
tail -f /var/www/discipletools/wp-content/debug.log
```

### Renouvellement SSL

```bash
# Test de renouvellement
certbot renew --dry-run

# Renouvellement forcé
certbot renew --force-renewal
```

### Sauvegarde de la base de données

```bash
# Export
mysqldump -u root -p discipletools > backup_dt_$(date +%Y%m%d).sql

# Import
mysql -u root -p discipletools < backup_dt_20241215.sql
```

### Mise à jour WordPress/DT Theme

Via l'interface admin WordPress :
1. **Dashboard** → **Updates**
2. Mettre à jour le thème Disciple.Tools

---

## 🛠️ Dépannage

### Erreur 502 Bad Gateway

```bash
# Vérifier PHP-FPM
systemctl status php8.2-fpm

# Redémarrer PHP-FPM
systemctl restart php8.2-fpm

# Vérifier le socket
ls -la /var/run/php/php8.2-fpm.sock
```

### Erreur 403 Forbidden

```bash
# Vérifier les permissions
chown -R www-data:www-data /var/www/discipletools
chmod -R 755 /var/www/discipletools
```

### Erreur de connexion à la base de données

```bash
# Tester la connexion MySQL
mysql -u dtuser -p discipletools

# Vérifier wp-config.php
cat /var/www/discipletools/wp-config.php | grep DB_
```

### Token API invalide

1. Vérifier que les domaines correspondent exactement (sans https://)
2. Vérifier l'heure UTC des deux serveurs (`date -u`)
3. Vérifier que le Site Link est publié (pas en brouillon)
4. Recopier le token depuis DT

```bash
# Synchroniser l'heure
timedatectl set-ntp true
systemctl restart systemd-timesyncd
```

### SSL ne fonctionne pas

```bash
# Vérifier que le DNS pointe vers le serveur
nslookup dt.freedev.dev

# S'assurer que le proxy Cloudflare est GRIS (DNS only)

# Réessayer
certbot --nginx -d dt.freedev.dev
```

### Page blanche WordPress

```bash
# Activer le debug
nano /var/www/discipletools/wp-config.php
```

Ajouter :
```php
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
```

Puis vérifier :
```bash
tail -f /var/www/discipletools/wp-content/debug.log
```

---

## 📞 URLs et Points d'accès

| Service | URL |
|---------|-----|
| Disciple.Tools | https://dt.freedev.dev |
| Admin WordPress | https://dt.freedev.dev/wp-admin |
| Formulaire contact | https://forms.freedev.dev |

---

## 📄 Fichiers de Configuration Référence

### Structure serveur Disciple.Tools

```
/var/www/discipletools/
├── wp-config.php           # Configuration WordPress
├── wp-content/
│   ├── themes/
│   │   └── disciple-tools-theme/
│   ├── plugins/
│   └── uploads/
└── ...

/etc/nginx/sites-available/discipletools  # Config Nginx
/etc/php/8.2/fpm/php.ini                  # Config PHP
```

### Structure serveur Formulaires

```
/var/www/formulaires/
├── config.php              # Configuration API & Turnstile
├── DiscipleToolsAPI.php    # Classe client API
├── AntiBot.php             # Protection Turnstile
├── index.php               # Formulaire de contact
├── weekly-report.php       # Rapport hebdomadaire
└── inscription-etudiant.php # Inscription éducation

/etc/nginx/sites-available/formulaires    # Config Nginx
```

---
