# magento2-installation
# 🚀 Step-by-Step Magento 2 Setup on Ubuntu 22.04 (Beginner Friendly Guide)



🔥 Want to Learn How Real Magento Applications Are Set Up in Production-Like Environments?

Many beginners struggle while setting up Magento locally or on cloud servers because Magento requires multiple services working together properly.

So here is a simple and practical step-by-step guide to install Magento 2 on Ubuntu 22.04.

This setup is very useful for:

✅ DevOps Engineers
✅ Magento Developers
✅ Cloud Engineers
✅ Production Support Engineers
✅ Beginners preparing for interviews

---

# 🖥️ Server Details

## Operating System

Ubuntu 22.04 LTS

## Recommended Minimum Configuration

* 4 GB RAM
* 2 CPU
* 20+ GB Storage

---

# 📦 Required Components

Magento requires the following services:

| Component                  | Version                  |
| -------------------------- | ------------------------ |
| Nginx                      | Latest                   |
| PHP                        | 8.2 / 8.3                |
| MySQL                      | 8.x                      |
| Elasticsearch / OpenSearch | Required                 |
| Composer                   | Latest                   |
| Redis                      | Optional but recommended |

---

# 🚀 Step 1: Update Server

```bash
sudo apt update && sudo apt upgrade -y
```

📸 Screenshot Placeholder:

* Show successful package update output

---

# 🚀 Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

Start and enable Nginx:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Check status:

```bash
systemctl status nginx
```

📸 Screenshot Placeholder:

* Nginx active (running)

---

# 🚀 Step 3: Install PHP 8.3 & Extensions

```bash
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

Install PHP:

```bash
sudo apt install php8.3 php8.3-fpm php8.3-cli php8.3-common php8.3-mysql php8.3-curl php8.3-xml php8.3-gd php8.3-mbstring php8.3-zip php8.3-bcmath php8.3-intl php8.3-soap php8.3-opcache unzip curl git -y
```

Verify:

```bash
php -v
```

📸 Screenshot Placeholder:

* PHP version output

---

# 🚀 Step 4: Install MySQL

```bash
sudo apt install mysql-server -y
```

Secure installation:

```bash
sudo mysql_secure_installation
```

Login:

```bash
sudo mysql
```

Create database:

```sql
CREATE DATABASE magento;
CREATE USER 'magento'@'localhost' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON magento.* TO 'magento'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

📸 Screenshot Placeholder:

* MySQL database creation

---

# 🚀 Step 5: Install Elasticsearch / OpenSearch

Magento requires search engine services.

Example:

```bash
sudo apt install opensearch -y
```

Check service:

```bash
systemctl status opensearch
```

📸 Screenshot Placeholder:

* OpenSearch running status

---

# 🚀 Step 6: Install Composer

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

Verify:

```bash
composer -V
```

📸 Screenshot Placeholder:

* Composer version output

---

# 🚀 Step 7: Download Magento

```bash
cd /var/www/html
```

Using Composer:

```bash
composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition magento2
```

📸 Screenshot Placeholder:

* Magento download progress

---

# 🚀 Step 8: Set Permissions

```bash
cd /var/www/html/magento2
sudo chown -R www-data:www-data /var/www/html/magento2
sudo chmod -R 755 /var/www/html/magento2
```

📸 Screenshot Placeholder:

* Permission commands output

---

# 🚀 Step 9: Configure Nginx

Create Magento virtual host:

```bash
sudo nano /etc/nginx/sites-available/magento
```

Add Magento Nginx configuration.

Enable site:

```bash
sudo ln -s /etc/nginx/sites-available/magento /etc/nginx/sites-enabled/
```

Test config:

```bash
sudo nginx -t
```

Restart:

```bash
sudo systemctl restart nginx
```

📸 Screenshot Placeholder:

* Nginx configuration success

---

# 🚀 Step 10: Configure Magento URLs in Database

After Magento installation, many engineers use local domains for development environments.

Example:

```text
magento.local
```

Magento stores base URLs inside the database table:

```text
core_config_data
```

## Check Current URLs

Login to MySQL:

```bash
mysql -u root -p
```

Select database:

```sql
USE magento;
```

Check URLs:

```sql
SELECT * FROM core_config_data WHERE path LIKE '%base_url%';
```

📸 Screenshot Placeholder:

* core_config_data table output

---

## Update Base URLs

For local setup:

```sql
UPDATE core_config_data 
SET value = 'http://magento.local/' 
WHERE path = 'web/unsecure/base_url';

UPDATE core_config_data 
SET value = 'https://magento.local/' 
WHERE path = 'web/secure/base_url';
```

📸 Screenshot Placeholder:

* Base URL update query

---

## Disable Secure Admin URL (For Local Testing)

Sometimes SSL is not configured locally.

Update:

```sql
UPDATE core_config_data 
SET value = 0 
WHERE path = 'web/secure/use_in_adminhtml';

UPDATE core_config_data 
SET value = 0 
WHERE path = 'web/secure/use_in_frontend';
```

Then flush cache:

```bash
php bin/magento cache:flush
```

📸 Screenshot Placeholder:

* Magento cache flush output

---

## Configure OpenSearch / Elasticsearch URL

Magento requires search service connectivity.

Check service:

```bash
curl -X GET http://localhost:9200
```

Expected response:

```json
{
  "name" : "node-1",
  "cluster_name" : "opensearch"
}
```

📸 Screenshot Placeholder:

* OpenSearch API response

---

## Common Search Engine Errors

### Error:

```text
Could not validate a connection to Elasticsearch
```

### Troubleshooting:

✅ Check service status:

```bash
systemctl status opensearch
```

✅ Verify port:

```bash
netstat -tulnp | grep 9200
```

✅ Check logs:

```bash
journalctl -u opensearch -n 100
```

✅ Restart service:

```bash
systemctl restart opensearch
```

📸 Screenshot Placeholder:

* OpenSearch troubleshooting logs

---

# 🚀 Step 11: Install Magento

Run Magento installation command:

```bash
php bin/magento setup:install \
--base-url=http://your-domain.com \
--db-host=localhost \
--db-name=magento \
--db-user=magento \
--db-password=StrongPassword \
--admin-firstname=Admin \
--admin-lastname=User \
--admin-email=admin@example.com \
--admin-user=admin \
--admin-password=Admin123@ \
--language=en_US \
--currency=USD \
--timezone=Asia/Kolkata \
--use-rewrites=1
```

📸 Screenshot Placeholder:

* Magento installation successful

---

# 🚀 Step 11: Magento Post-Installation Commands

```bash
php bin/magento deploy:mode:set developer
php bin/magento cache:flush
php bin/magento indexer:reindex
```

📸 Screenshot Placeholder:

* Magento CLI successful output

---

# 🚀 Step 12: Access Magento

Frontend:

```text
http://your-domain.com
```

Admin Panel:

```text
http://your-domain.com/admin
```

📸 Screenshot Placeholder:

* Magento homepage
* Magento admin login page

---

# 🔥 Magento Troubleshooting Guide

Real-time troubleshooting is one of the most important skills for Magento and DevOps engineers.

---

## 1. Magento Homepage Not Loading

### Symptoms:

* Blank page
* 404 error
* 500 Internal Server Error

### Troubleshooting Steps:

✅ Check Nginx:

```bash
systemctl status nginx
```

✅ Check PHP-FPM:

```bash
systemctl status php8.3-fpm
```

✅ Check logs:

```bash
tail -f /var/log/nginx/error.log
```

```bash
tail -f var/log/system.log
```

### Fix:

* Restart services
* Correct permissions
* Validate Nginx configuration

---

## 2. Magento Admin Login Redirect Loop

### Root Cause:

Usually incorrect secure/unsecure base URLs.

### Fix:

Check:

```sql
SELECT * FROM core_config_data WHERE path LIKE '%base_url%';
```

Disable secure URLs locally if SSL not configured.

---

## 3. Static Files Not Loading

### Symptoms:

* CSS missing
* JS not loading
* Broken frontend design

### Fix:

```bash
php bin/magento setup:static-content:deploy -f
```

Clear cache:

```bash
php bin/magento cache:flush
```

---

## 4. Permission Issues

### Symptoms:

* Cache write errors
* var generation failures
* pub/static issues

### Fix:

```bash
sudo chown -R www-data:www-data /var/www/html/magento2
find var generated vendor pub/static pub/media app/etc -type f -exec chmod g+w {} +
find var generated vendor pub/static pub/media app/etc -type d -exec chmod g+ws {} +
```

---

## 5. Database Connection Error

### Error:

```text
SQLSTATE[HY000] [1045] Access denied
```

### Troubleshooting:

✅ Verify DB credentials:

```bash
cat app/etc/env.php
```

✅ Test MySQL login manually.

### Fix:

* Correct username/password
* Restart MySQL service

---

## 6. Elasticsearch/OpenSearch Connection Failed

### Troubleshooting:

```bash
curl localhost:9200
```

```bash
systemctl status opensearch
```

### Fix:

* Restart OpenSearch
* Verify service port
* Check memory allocation

---

## 7. 502 Bad Gateway

### Root Cause:

PHP-FPM down.

### Fix:

```bash
systemctl restart php8.3-fpm
```

Check logs:

```bash
journalctl -xe
```

---

## 8. Magento Cron Not Running

### Symptoms:

* Emails not sending
* Reindex pending
* Scheduled tasks failing

### Check Cron:

```bash
crontab -l
```

### Run manually:

```bash
php bin/magento cron:run
```

---

## 9. Redis Cache Issues

### Symptoms:

* Slow pages
* Session issues
* Random cache problems

### Troubleshooting:

```bash
redis-cli ping
```

### Fix:

```bash
systemctl restart redis
```

---

# 🔥 Common Errors During Magento Setup

## 1. PHP Extensions Missing

### Error:

```text
Missing required PHP extension
```

### Fix:

Install missing extensions and restart PHP-FPM.

---

## 2. Permission Issues

### Symptoms:

* Static files not loading
* 403 Forbidden
* var/cache write failures

### Fix:

```bash
sudo chown -R www-data:www-data /var/www/html/magento2
```

---

## 3. Elasticsearch Connection Error

### Symptoms:

Magento install fails.

### Fix:

```bash
systemctl restart opensearch
```

---

## 4. 502 Bad Gateway

### Root Cause:

PHP-FPM not running.

### Fix:

```bash
systemctl restart php8.3-fpm
```

---

# 🎯 Important Skills Learned From This Setup

✅ Linux Administration
✅ Nginx Configuration
✅ PHP-FPM Management
✅ MySQL Administration
✅ Magento CLI
✅ Troubleshooting
✅ Permissions Management
✅ Production Debugging

---

# 💡 Tips For Beginners

If you want to become a DevOps or Magento Engineer:

Practice:

* Magento setup multiple times
* Log troubleshooting
* Nginx debugging
* Database troubleshooting
* Cache management
* Production issue handling

This gives real-time experience used in companies.

---

# 🔥 Final Message

Setting up Magento manually helps engineers understand:

* How web applications work
* How backend services connect
* How production environments are managed
* How troubleshooting is performed in real projects

This is one of the best hands-on projects for DevOps and Magento beginners.

#Magento #DevOps #Ubuntu #Linux #Nginx #PHP #MySQL #OpenSearch #Cloud #AWS #ProductionSupport #Backend #CloudEngineer #Troubleshooting #WebDevelopment #Magento2 #Infrastructure #SRE

