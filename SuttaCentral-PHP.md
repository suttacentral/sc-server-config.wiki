# SuttaCentral PHP

**Note: This is currently out-of-date.**

Install PHP:

```sh
apt-get install -y php5 php5-mysql libapache2-mod-php5
```

Add a database using MySQL `root`:

```mysql
CREATE DATABASE sc_php CHARACTER SET utf8;
CREATE USER sc_php@localhost IDENTIFIED BY '...';
GRANT ALL PRIVILEGES ON sc_php.* TO sc_php@localhost;
FLUSH PRIVILEGES;
```

Copy the files and db to the `/tmp` directory.

*FIXME* Import the database:

```sh
mysql -u root -p`cat /root/mysql-root-password` sc_php \
  < /tmp/suttacen_m2-15-may-2013.sql
```

*FIXME* Extract and update the files:

```sh
mkdir -p /var/www/suttacentral-php
cd /var/www/suttacentral-php
tar jxf /tmp/sc-15-may-2013.tar.bz2
chown www-data:www-data -R new
chmod 640 new/includes/db.inc.php
```

Edit `new/includes/db.inc.php` and update it with the database credentials.

Create the file `/etc/apache2/sites-available/sc-php`:

```apache
<VirtualHost *:80>
  ServerName php.suttacentral.net
  DocumentRoot /var/www/suttacentral-php
  RedirectMatch ^/$ /new/
  <Directory /var/www/suttacentral-php>
    AllowOverride all
    Order allow,deny
    Allow from all
  </Directory>
</VirtualHost>
```

Enable it and the `rewrite` mod and restart `apache`:

```sh
a2ensite sc-php
a2enmod rewrite
service apache2 restart
```
