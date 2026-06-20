# WordPress Setup on Ubuntu EC2 (Apache + PHP + MySQL)

## Architecture

```text
AWS EC2 (Ubuntu)
       │
       ▼
    Apache
       │
       ▼
      PHP
       │
       ▼
    WordPress
       │
       ▼
     MySQL
```

---

# Step 1: Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 2: Install Apache

Install Apache Web Server:

```bash
sudo apt install apache2 -y
```

Enable and start Apache:

```bash
sudo systemctl enable apache2
sudo systemctl start apache2
```

Verify:

```bash
sudo systemctl status apache2
```

Expected:

```text
active (running)
```

Open browser:

```text
http://<EC2-PUBLIC-IP>
```

You should see the Apache default page.

---

# Step 3: Install PHP

Install PHP and required extensions:

```bash
sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-zip php-intl -y
```

Verify PHP:

```bash
php -v
```

Example:

```text
PHP 8.x.x
```

Verify Apache PHP module:

```bash
apache2ctl -M | grep php
```

Expected:

```text
php_module (shared)
```

---

# Step 4: Test PHP

Create a PHP test page:

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Restart Apache:

```bash
sudo systemctl restart apache2
```

Open:

```text
http://<EC2-PUBLIC-IP>/info.php
```

You should see the PHP Information page.

---

# Step 5: Install MySQL

Install MySQL Server:

```bash
sudo apt install mysql-server -y
```

Verify:

```bash
sudo systemctl status mysql
```

Expected:

```text
active (running)
```

Login as root:

```bash
sudo mysql -u root
```

---

# Step 6: Create WordPress Database

Inside MySQL:

```sql
CREATE DATABASE wordpress;
```

Verify:

```sql
SHOW DATABASES;
```

Exit:

```sql
EXIT;
```

---

# Step 7: Create WordPress Database User

Login again:

```bash
sudo mysql -u root
```

Create user:

```sql
CREATE USER 'wordpress'@'localhost'
IDENTIFIED WITH caching_sha2_password BY 'Qw#1erty';
```

Grant permissions:

```sql
GRANT ALL PRIVILEGES
ON wordpress.*
TO 'wordpress'@'localhost';
```

Apply changes:

```sql
FLUSH PRIVILEGES;
```

Verify:

```sql
SHOW GRANTS FOR 'wordpress'@'localhost';
```

Exit:

```sql
EXIT;
```

---

# Step 8: Test Database User

Login using the new user:

```bash
mysql -u wordpress -p
```

Enter password:

```text
Qw#1erty
```

Verify access:

```sql
SHOW DATABASES;
```

You should see:

```text
wordpress
```

Exit:

```sql
EXIT;
```

---

# Step 9: Download WordPress

Move to temporary directory:

```bash
cd /tmp
```

Download WordPress:

```bash
wget https://wordpress.org/latest.tar.gz
```

Extract:

```bash
tar -xzf latest.tar.gz
```

Copy files:

```bash
sudo cp -r wordpress/* /var/www/html/
```

---

# Step 10: Configure Permissions

Set ownership:

```bash
sudo chown -R www-data:www-data /var/www/html
```

Set permissions:

```bash
sudo chmod -R 755 /var/www/html
```

---

# Step 11: Remove Apache Default Page

Apache serves index.html before index.php.

Remove default page:

```bash
sudo rm /var/www/html/index.html
```

Verify:

```bash
ls -l /var/www/html/index.*
```

Expected:

```text
index.php
```

---

# Step 12: Restart Apache

```bash
sudo systemctl restart apache2
```

Verify:

```bash
sudo systemctl status apache2
```

Expected:

```text
active (running)
```

---

# Step 13: Complete WordPress Installation

Open:

```text
http://<EC2-PUBLIC-IP>
```

WordPress setup screen should appear.

Enter:

```text
Database Name : wordpress
Username      : wordpress
Password      : Qw#1erty
Database Host : localhost
Table Prefix  : wp_
```

Click Submit.

---

# Step 14: Create Admin User

Provide:

```text
Site Title
Admin Username
Admin Password
Admin Email
```

Click Install WordPress.

---

# WordPress Login URL

```text
http://<EC2-PUBLIC-IP>/wp-admin
```

Login using the admin credentials created during setup.

---

# Useful Commands

Restart Apache:

```bash
sudo systemctl restart apache2
```

Restart MySQL:

```bash
sudo systemctl restart mysql
```

Check Apache Logs:

```bash
sudo tail -f /var/log/apache2/error.log
```

Check MySQL Status:

```bash
sudo systemctl status mysql
```

Check PHP Version:

```bash
php -v
```

---

# Final Architecture

```text
Internet
    │
    ▼
AWS Security Group
    │
    ▼
Ubuntu EC2
 ├── Apache
 ├── PHP
 ├── WordPress
 └── MySQL
```
