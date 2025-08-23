# 🟡 AWS Basics Hands‑on Guide (Step‑by‑Step)

| Section | Topic |
|---------|-------|
| 0️⃣ | [Cloud Fundamentals](#0-📚-cloud-fundamentals) |
| 0️⃣ | [EC2 vs RDS vs S3 (at a glance)](#ec2-vs-rds-vs-s3-at-a-glance) |
| 0️⃣ | [Why virtual machines (VMs)?](#why-virtual-machines-vms) |
| 1️⃣ | [Prerequisites](#1-🧰-prerequisites) |
| 2️⃣ | [SSH & SCP Basics (Windows & Mac)](#2-🔑-ssh--scp-basics-windows--mac) |
| 2️⃣ | [Windows — SSH & SCP](#2-a-windows-cmd-powershell-—-ssh--scp) |
| 2️⃣ | [macOS — SSH & SCP](#2-b-macos-—-ssh--scp) |
| 2️⃣ | [Keep-alive settings](#2-c-🛡️-keep-alive-avoid-idle-disconnects) |
| 3️⃣ | [Linux Basics](#3-🐧-linux-basics-you-used-today) |
| 4️⃣ | [Build a Web Server on EC2 (Apache)](#4-🌐-build-a-web-server-on-ec2-apache) |
| 5️⃣ | [Install PHP 8 & Test](#5-🐘-install-php-8--test) |
| 6️⃣ | [Install MySQL Server on EC2](#6-🐬-install-mysql-server-on-ec2-community-edition) |
| 7️⃣ | [Amazon RDS (MySQL) from EC2](#7-🛢️-amazon-rds-mysql-from-ec2) |
| 8️⃣ | [AMI Snapshot & Cleanup](#8-💾-ami-snapshot--cleanup) |
| 9️⃣ | [Troubleshooting Cheatsheet](#9-⚠️-troubleshooting-cheatsheet) |
| 🔟 | [What you learned today](#10-🧠-what-you-learned-today) |
| 🔟+1️⃣ | [Step-by-Step EC2 + Apache + PHP Commands](#1️⃣-connect-to-your-ec2-instance) |
```


## 0) 📚 Cloud Fundamentals

* **SaaS → “Just use it.”** You only use the application; provider manages platform & infrastructure. *Examples: Gmail, Salesforce.*
* **PaaS → “You build the app; provider runs the environment.”** You focus on code; provider manages runtime, scaling, OS. *Examples: AWS Elastic Beanstalk, Heroku.*
* **IaaS → “You build and manage almost everything.”** You get virtual machines, networks, disks; you install OS packages, runtimes, and apps. *Examples: Amazon EC2, EBS, VPC.*

### EC2 vs RDS vs S3 (at a glance)

* **EC2 (compute/VM)**: Run servers you fully control (OS, packages, apps). Great for custom workloads. 💻
* **RDS (managed database)**: Provider runs MySQL/PostgreSQL/etc. You get endpoints, not OS access. Lower ops burden. 🗄️
* **S3 (object storage)**: Store files (objects) cheaply and durably; not a server or DB. 📦

### Why virtual machines (VMs)?

Isolation, fast provisioning, snapshots/AMIs, consistent environments, and scaling flexibility. ✅

---

## 1) 🧰 Prerequisites

* AWS account with access to **EC2**, **RDS**, **VPC**, **Security Groups**.
* A **key pair (.pem)** created/downloaded from: **EC2 → Key Pairs**.
* On your PC:

  * **Windows 10/11**: Built‑in **OpenSSH** (PowerShell/CMD).
  * **macOS**: Terminal with OpenSSH.

> 🔐 **Keep your .pem private.** Do not share. On Windows, ensure only *your* user can read it. On macOS, `chmod 600`.

---

## 2) 🔑 SSH & SCP Basics (Windows & Mac)

### What is SSH?

* **SSH (Secure Shell)** securely connects to remote Linux servers.
* Uses **public‑key authentication** (your `.pem` file) instead of a password.
* If you have `ssh`, you also have `scp` for file transfers.

---

### 2‑A) Windows (CMD/PowerShell) — SSH & SCP

#### 🗂️ Step 1: Prepare the .pem (when newly downloaded)

1. Open **File Explorer** to the folder containing the `.pem` file.
2. Click the address bar, type `cmd`, press **Enter** (opens CMD in that folder).
3. Run (replace the filename with yours):

   ```bat
   icacls "YOUR.pem" /inheritance:r
   icacls "YOUR.pem" /grant:r %USERNAME%:R
   ```

   Example:

   ```bat
   icacls "20250823-potato-key.pem" /inheritance:r
   icacls "20250823-potato-key.pem" /grant:r %USERNAME%:R
   ```

   > 🎯 Makes the file readable **only** by you (OpenSSH requirement).

#### 🛰️ Step 2: Get your SSH command from the console

4. AWS Console → **EC2** → **Instances** → select your instance → **Connect**.
5. Choose **SSH client** tab.
6. Copy the suggested command under: *“Use your instance’s public DNS to connect:”*

> ✍️ **Your SSH command:**

```
ssh -i "YOUR.pem" ec2-user@<your-public-dns-or-ip>
```

* `ec2-user` is the default username for **Amazon Linux**.
* `ec2-XX-XX-XX-XX.ap-northeast-1.compute.amazonaws.com` is your instance hostname.

#### 🔗 Step 3: Connect

7. In the same CMD window (in your `.pem` folder), run your SSH command.
8. If asked *“Are you sure you want to continue connecting?”*, type **yes**.
9. When you see a prompt like `[ec2-user@ip-###-##-##-## ~]$`, you are in. ✅

#### 🚪 Step 4: Disconnect

```bash
exit
```

#### 📤 SCP (Windows → EC2)

👉 Uses **SCP** (secure copy) to transfer a file:

* `-i %PEM%` → tells SCP to use your key file (`20250823-potato-key.pem`)
* `aws4-1.txt` → the local file you want to upload
* `ec2-user@%EC2%:/home/ec2-user/` → the destination:

  * user: `ec2-user`
  * host: `%EC2%` (your EC2’s DNS)
  * path: `/home/ec2-user/` inside the instance


To make repeated transfers easier, set environment variables (CMD):

```bat
set EC2=<your-public-hostname>
set PEM=<your-pem-filename>
scp -i %PEM% <local-file-path> ec2-user@%EC2%:/home/ec2-user/
```

Example:

```bat
set EC2=ec2-52-69-25-183.ap-northeast-1.compute.amazonaws.com
set PEM=20250823-potato-key.pem
scp -i %PEM% aws4-1.txt ec2-user@%EC2%:/home/ec2-user/
```

> 🧯 **Windows tips if SSH fails**: Ensure the instance has a **Public IPv4** or connect via **Session Manager**; Security Group allows **TCP 22** from your IP; you’re not using a **private** IP like `10.x.x.x` from home.

---

### 2‑B) macOS — SSH & SCP

#### 🗂️ Step 1: Prepare the .pem

```bash
chmod 600 "YOUR.pem"
```

Example:

```bash
chmod 600 "20250823-potato-key.pem"
```

#### 🛰️ Step 2: Get your SSH command (same as Windows)

AWS Console → **EC2** → **Instances** → **Connect** → **SSH client** → copy the command.

#### 🔗 Step 3: Connect

```bash
ssh -i "20250823-potato-key.pem" ec2-user@ec2-52-69-25-183.ap-northeast-1.compute.amazonaws.com
```

Accept the first‑time fingerprint prompt with `yes`.

#### 🚪 Step 4: Disconnect

```bash
exit
```

#### 📤 SCP (macOS → EC2)

```bash
export EC2=<your-public-hostname>
export PEM=./<your-pem-filename>
scp -i "$PEM" <local-file-path> ec2-user@$EC2:/home/ec2-user/
```

Example:

```bash
export EC2=ec2-52-69-25-183.ap-northeast-1.compute.amazonaws.com
export PEM=./20250823-potato-key.pem
scp -i "$PEM" ~/Desktop/sample.txt ec2-user@$EC2:/home/ec2-user/
```

---

### 2‑C) 🛡️ Keep‑alive (avoid idle disconnects)

**Server side** (`/etc/ssh/sshd_config`):

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
echo 'ClientAliveInterval 60' | sudo tee -a /etc/ssh/sshd_config
echo 'ClientAliveCountMax 3' | sudo tee -a /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart sshd
```

**Client side** (create or edit config):

* macOS/Linux: `~/.ssh/config`
* Windows: `%USERPROFILE%\.ssh\config`

```text
Host *
  ServerAliveInterval 60
  ServerAliveCountMax 3
```

> ℹ️ Some NAT/Firewalls only track client→server traffic; using client keep‑alive is the most reliable.

---

## 3) 🐧 Linux Basics you used today

* `ls -l` — list files (long format)
* `cd DIR` — change directory
* `sudo CMD` — run with admin privileges
* `vi FILE` — edit a file (press `i` to insert, `Esc`, `:w` save, `:q` quit)
* `systemctl start|stop|status|enable SERVICE` — manage services
* `chmod` — change permissions (⚠️ avoid `777` in production)

---

## 4) 🌐 Build a Web Server on EC2 (Apache)

> ✅ Make sure your **Security Group** allows inbound **HTTP (TCP/80)** from your IP or `0.0.0.0/0` (for testing).

### Install Apache

```bash
sudo yum -y install httpd
```

### Start & Check

```bash
sudo systemctl start httpd
sudo systemctl status httpd
```

Should show **active (running)**.

### Enable on boot

```bash
sudo systemctl enable httpd
sudo systemctl is-enabled httpd
```

---

## 5) 🐘 Install PHP 8 & Test

### Install PHP & MySQL driver

```bash
sudo yum -y install php
sudo yum -y install php-mysqlnd
```

Check:

```bash
yum list installed | grep php
php -v
```

Restart Apache to load PHP:

```bash
sudo systemctl restart httpd
```

### Create simple content

```bash
cd /var/www
sudo chmod 777 html   # ⚠️ Demo only; use least privilege in real systems
cd html
vi a.html
```

Put this single line, save, quit:

```html
<h1>aiueo</h1>
```

Visit: `http://<EC2_PUBLIC_IP>/a.html`

Create `b.php`:

```bash
vi b.php
```

Contents:

```php
<?php
echo "aiueo";
phpinfo();
?>
```

Visit: `http://<EC2_PUBLIC_IP>/b.php` (should show PHP info page with “aiueo” on top).

---

## 6) 🐬 Install MySQL Server on EC2 (Community Edition)

> If you will use **Amazon RDS**, you *don’t need* to install MySQL on EC2. This section is for a self‑managed DB.

### Remove MariaDB libs (if present)

```bash
sudo yum remove mariadb-libs
```

### Add MySQL YUM repo & GPG key

```bash
sudo yum -y localinstall https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023
sudo yum repolist
```

### Install server & dev libs

```bash
sudo yum -y install --enablerepo=mysql80-community mysql-community-server
sudo yum -y install --enablerepo=mysql80-community mysql-community-devel
```

Check what got installed:

```bash
yum list installed | grep mysql
```

### Enable & start

```bash
sudo systemctl enable mysqld
sudo systemctl start mysqld
systemctl status mysqld.service
```

### Get temporary root password & set a new one

```bash
sudo touch /var/log/mysqld.log
sudo cat /var/log/mysqld.log | grep 'temporary password'
```

Look for a line like:

```
A temporary password is generated for root@localhost: <PASSWORD_HERE>
```

Login and change the password:

```bash
mysql -u root -p
# enter the temporary password
```

Inside MySQL, set a new strong password (example shown; choose your own):

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'AWSaws-0803@';
```

### Create DB, table, and data

```sql
SHOW DATABASES;
CREATE DATABASE test;
USE test;

CREATE TABLE users (
  user_id INT,
  name TEXT,
  age INT,
  email TEXT
);

INSERT INTO users (user_id, name, age, email) VALUES
(1,'sato',30,'sato@test.com'),
(2,'tanaka',28,'tanaka@test.com'),
(3,'suzuki',35,'suzuki@test.com');

SELECT * FROM users;
```

### PHP script to read from local MySQL

```bash
cd /var/www/html
vi db.php
```

`db.php`:

```php
<?php
echo "aiueo";
ini_set('display_errors', 'On');
ini_set('error_reporting', E_ALL);

$dsn = 'mysql:host=localhost; dbname=test; charset=utf8';
$user = 'root';
$pass = 'AWSaws-0803@'; // use your own strong password

try {
  $dbh = new PDO($dsn, $user, $pass);
  $dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
  $SQL = 'SELECT * FROM users';
  $stmt = $dbh->prepare($SQL);
  $stmt->execute();
  while ($row = $stmt->fetch()) {
    echo '<pre>';
    print_r($row);
    echo '</pre>';
  }
} catch (PDOException $e) {
  echo 'Error: '.$e->getMessage();
}
```

Visit: `http://<EC2_PUBLIC_IP>/db.php`

---

## 7) 🛢️ Amazon RDS (MySQL) from EC2

> RDS gives you a managed MySQL endpoint — no OS admin, just connect to the host.

### 7‑A) Connect from EC2 to RDS

1. Note your **RDS endpoint** (example):

   ```
   potato-20250823-rds.c50ey02mg1yi.ap-northeast-1.rds.amazonaws.com
   ```
2. From your EC2 shell:

   ```bash
   mysql -u admin -p -h <RDS-ENDPOINT>
   # password = the one you set when creating RDS (example: admin1234)
   ```

### 7‑B) Create schema/table/data

```sql
SHOW DATABASES;
CREATE DATABASE rds1;
USE rds1;

CREATE TABLE users1 (
  user_id INT AUTO_INCREMENT,
  name TEXT,
  age INT,
  email TEXT,
  PRIMARY KEY (user_id)
);

INSERT INTO users1 (name, age, email) VALUES
('sato',30,'sato@test.com'),
('tanaka',28,'tanaka@test.com'),
('suzuki',35,'suzuki@test.com');

SELECT * FROM users1;
```

Exit with `exit`.

### 7‑C) PHP script to read from RDS

```bash
cd /var/www/html
vi db_rds.php
```

`db_rds.php` (replace `HOST_HERE` with your RDS endpoint):

```php
<?php
echo "aiueo";
ini_set('display_errors', 'On');
ini_set('error_reporting', EALL);

$dsn = 'mysql:host=HOST_HERE; dbname=rds1; charset=utf8';
$user = 'admin';
$pass = 'admin1234'; // choose a strong password in real use

try {
  $dbh = new PDO($dsn, $user, $pass);
  $dbh->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
  $SQL = 'SELECT * FROM users1';
  $stmt = $dbh->prepare($SQL);
  $stmt->execute();
  while ($row = $stmt->fetch()) {
    echo '<pre>';
    print_r($row);
    echo '</pre>';
  }
} catch (PDOException $e) {
  echo 'Error: '.$e->getMessage();
}
```

Visit: `http://<EC2_PUBLIC_IP>/db_rds.php`

> 🔒 Ensure Security Groups allow EC2 → RDS on MySQL port **3306** and that RDS is not publicly exposed unless intended.

---

## 8) 💾 AMI Snapshot & Cleanup

### Create an AMI (so you can resume later)

1. EC2 → **Instances** → select your instance.
2. **Actions → Image and templates → Create image**.
3. Name it like `myname-2025-08-23-ami` → **Create image**.

> 📸 AMIs capture the instance disk state.

### Tear down when done (avoid charges)

* **Terminate EC2 instance** (Slide 80).
* **Delete VPC** if it was for the lab (Slide 81).
* **Delete Security Groups** not in use (Slide 83).
* Keep the **Key Pair** if you’ll use it tomorrow.

---

## 9) ⚠️ Troubleshooting Cheatsheet

* **Permission denied (publickey)**:

  * Windows: ensure `.pem` has only your read permission (`icacls YOUR.pem /inheritance:r` then `/grant:r %USERNAME%:R`).
  * macOS: `chmod 600 YOUR.pem`.
  * Confirm you are using **Public IPv4** (not `10.x.x.x`), and SG allows **TCP 22** from your IP.
* **Timeout to 10.x.x.x**: That’s a private IP; from home you need a **Public IP**, **bastion**, or **SSM Session Manager**.
* **No Public IPv4**: Assign an **Elastic IP** (EC2 → Networking → Manage IP addresses) or use **Session Manager**.
* **Port 80 vs 22**: SSH is port **22**; port **80** is HTTP (web). Don’t change SSH to 80 unless you know why.
* **File locked on Windows**: If `.pem` can’t be moved/edited, fix ownership/ACLs, ensure no OneDrive/AV lock, or use Safe Mode.

---

## 10) 🧠 What you learned today

* AWS service models: **SaaS / PaaS / IaaS** in plain words.
* Differences between **EC2, RDS, S3**.
* SSH & SCP from **Windows/macOS** using **.pem** securely.
* Basic Linux commands and editing with **vi**.
* Installing & running **Apache (httpd)** + **PHP 8** on Amazon Linux.
* Installing **MySQL** on EC2 and connecting from **PHP**.
* Connecting from EC2 to **Amazon RDS**, querying data from PHP.
* Creating an **AMI** and cleaning up resources to control cost.

---



### 1️⃣ Connect to your EC2 instance

```bash
ssh -i "potato-20250826-key.pem" ec2-user@52.196.251.143
```

* `ssh` → Secure Shell, used to connect to a remote server securely.
* `-i "potato-20250826-key.pem"` → Specifies the private key file for authentication.
* `ec2-user` → Default username for Amazon Linux instances.
* `52.196.251.143` → Public IP of your EC2 instance.

✅ This logs you into your EC2 server.

---

### 2️⃣ Install Apache (httpd)

```bash
sudo yum -y install httpd
```

* `sudo` → Run as root (administrator).
* `yum` → Package manager for Amazon Linux / RedHat.
* `-y` → Automatically answer “yes” to prompts.
* `install httpd` → Installs the Apache web server.

---

### 3️⃣ Start Apache

```bash
sudo systemctl start httpd
```

* `systemctl` → Manage services on Linux.
* `start httpd` → Starts the Apache web server immediately.

---

### 4️⃣ Enable Apache at boot

```bash
sudo systemctl enable httpd
```

* Ensures Apache automatically starts **every time the server boots**.

---

### 5️⃣ Check if PHP is installed

```bash
yum list installed | grep php
```

* `yum list installed` → Lists all installed packages.
* `grep php` → Filters the list to show only packages containing "php".

✅ Checks whether PHP is already installed.

---

### 6️⃣ Install PHP

```bash
sudo yum -y install php
```

* Installs the main PHP package.

---

### 7️⃣ Install PHP MySQL module

```bash
sudo yum -y install php-mysqlnd
```

* `php-mysqlnd` → PHP module for connecting to MySQL databases.

---

### 8️⃣ Verify PHP installation

```bash
yum list installed | grep php
```

* Confirms PHP and its modules are installed.

---

### 9️⃣ Check PHP version

```bash
php -v
```

* Displays installed PHP version and build info.

---

### 🔟 Restart Apache to apply PHP

```bash
sudo systemctl restart httpd
```

* After installing PHP, Apache needs a **restart** to load PHP module.

---

### 1️⃣1️⃣ Navigate to web root

```bash
cd /var/www
```

* `/var/www` → Default directory where web files live.

---

### 1️⃣2️⃣ List files

```bash
ls -l
```

* Lists files in the current directory in **long format** (permissions, owner, size, date).

---

### 1️⃣3️⃣ Navigate to html folder

```bash
cd html
```

* `/var/www/html` → Default **web-accessible directory** for Apache.

---

### 1️⃣4️⃣ Create/Edit PHP file

```bash
vi b.php
```

* Opens `vi` editor to create or edit `b.php`.
* You can write your PHP code here. Example:

```php
<?php
echo "Hello, Potato!";
?>
```

---

### 1️⃣5️⃣ Move PHP file to web root

```bash
mv b.php /var/www/html
```

* Moves `b.php` into `/var/www/html` so it can be accessed via the browser:
  `http://52.196.251.143/b.php`

---

✅ **Summary of workflow:**

1. Connect to EC2
2. Install Apache
3. Install PHP + MySQL module
4. Restart Apache
5. Put PHP file in `/var/www/html`
6. Access via browser

---

