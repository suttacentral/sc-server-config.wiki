# SuttaCentral Python

## 1. Install Dependencies

Install [[Python 3.3|Install Python]], and:

```sh
apt-get install -y libmysqlclient-dev
```

## 2. Create Users

Create the two users `sc-staging` and `sc-production` with SSH keys:

```sh
adduser \
  --shell /bin/bash \
  --gecos 'SuttaCentral Staging' \
  --disabled-password \
  sc-staging
adduser \
  --shell /bin/bash \
  --gecos 'SuttaCentral Production' \
  --disabled-password \
  sc-production

sudo -u sc-staging -H ssh-keygen \
  -t rsa -b 2048 -N '' \
  -f /home/sc-staging/.ssh/id_rsa
sudo -u sc-production -H ssh-keygen \
  -t rsa -b 2048 -N '' \
  -f /home/sc-production/.ssh/id_rsa
```

Add the SSH keys to `gitolite-admin` and add `sc-staging` and `sc-production` to the `suttacentral` repository.

## 3. Setup virtualenv for Users

Setup [[virtualenv|Install virtualenv]] for `sc-staging` and `sc-production`. Create an environment for each with:

```sh
mkvirtualenv -p `which python3.3` suttacentral
```

## 4. Clone Repositories

As `sc-staging` and `sc-production`, clone and setup the repository:

```sh
workon suttacentral
cd $HOME
git clone git@git.suttacentral.net:suttacentral.git suttacentral
cd suttacentral
git clone git@git.suttacentral.net:suttacentral-text.git text
pip install -r requirements.txt
cp local.conf-example local.conf
chmod 600 local.conf
cp daemonize-example daemonize
```

Edit `local.conf` to look something like this:

```
[global]
    engine.autoreload.on: False
    log.screen: False
    server.socket_port: 8087
[app]
    app_log_level: 'INFO'
    console_log_level: 'ERROR'
[mysql]
    user: 'sc_staging'
    password: '...'
    db: 'sc_staging'
```

*Note: The MySQL users are not created in this step! See Step 5 below.*

You'll need to assign a password for each user. Set `server.socket_port` to `8087` for `sc-staging` and `8086` for `sc-production`. Set the `mysql` `user` and `db` to `sc_staging` for `sc-staging` and `sc_production` for `sc-production`.

Similarly, edit `daemonize`.

## 5. Setup Database

For both `sc-production` and `sc-staging`, we now create the MySQL user and set its authorization:

```sh
make create-db-user
make setup-db-auth
```

Then, manually import the databases.

## 6. Setup Apache

Create `/etc/apache2/sites-available/sc-staging`:

```apache
<VirtualHost *:80>

  ServerName staging.suttacentral.net
  CustomLog ${APACHE_LOG_DIR}/sc-staging-access.log combined
  ErrorLog ${APACHE_LOG_DIR}/sc-staging-error.log

  DocumentRoot /home/sc-staging/suttacentral/static
  <Directory /home/sc-staging/suttacentral/static>
    Order Deny,Allow
    Allow from all
    AllowOverride None
  </Directory>

  # Prevent robots on the staging site.
  Alias /robots.txt /home/sc-staging/suttacentral/static/norobots.txt

  Include /home/sc-staging/suttacentral/apache/common.conf

  ProxyPassMatch ^/(css/|fonts/|img/|js/|404.html|apple-touch-icon.*\.png|favicon\.ico$|humans\.txt$|maintenance\.html|robots\.txt$) !

  <Proxy *>
    Order Deny,Allow
    Allow from all
  </Proxy>

  ProxyPass / http://localhost:8087/ max=1 retry=0
  ProxyPassReverse / http://localhost:8087/
  ProxyPreserveHost On

</VirtualHost>
```

Currently `sc-production` is for PHP, but in the future, we'll do the same for `sc-production` with the port set to `8086`, and removing the norobots Alias section.

Enable the necessary modules and restart `apache`:

```sh
a2enmod deflate expires headers mime proxy proxy_http setenvif
service apache2 restart
```

## 7. Setup Supervisor

Edit `/etc/supervisor/conf.d/sc-staging.conf`:

```
[program:sc-staging]
command=/home/sc-staging/suttacentral/daemonize
user=sc-staging
autorestart=true
```

Currently `sc-production` is for PHP, but in the future, we'll do the same for `sc-production`.

Then, restart supervisor:

```sh
supervisorctl restart
```
