# SuttaCentral Old

## 1. Create User

Create the `sc-old` and an SSH key:

```sh
adduser \
  --shell /bin/bash \
  --gecos 'SuttaCentral Old' \
  --disabled-password \
  sc-old

sudo -u sc-old -H ssh-keygen \
  -t rsa -b 2048 -N '' \
  -f /home/sc-old/.ssh/id_rsa
```

Add the SSH key to `gitolite-admin` and add `sc-old` to the `suttacentral-old` repository.

## 2. Setup Database

Add a `sc_old` user to MySQL with limited permissions using MySQL `root`:

```mysql
CREATE DATABASE sc_old CHARACTER SET utf8;
CREATE USER sc_old@localhost IDENTIFIED BY '...';
GRANT ALL PRIVILEGES ON sc_old.* TO sc_old@localhost;
FLUSH PRIVILEGES;
```

Load the database dump into `sc_old`.

## 3. Clone Repositories

As the `sc-old` user, clone and setup the repository:

```sh
cd $HOME
git clone git@git.suttacentral.net:suttacentral-old.git suttacentral-old
cd suttacentral-old
cp db.php-example db.php
```

Edit `db.php` with the database credentials.

## 4. Setup Apache

Create the file `/etc/apache2/sites-available/sc-old`:

```apache
<VirtualHost *:80>
  ServerName old.suttacentral.net
  CustomLog ${APACHE_LOG_DIR}/sc-old-access.log combined
  ErrorLog ${APACHE_LOG_DIR}/sc-old-error.log
  DocumentRoot /home/sc-old/suttacentral-old
  Redirect /new/ http://suttacentral.net/
  <Directory /home/sc-old/suttacentral-old>
    AllowOverride none
    Order allow,deny
    Allow from all
  </Directory>
</VirtualHost>
```

Enable it and reload `apache`:

```sh
a2ensite sc-old
service apache2 reload
```
