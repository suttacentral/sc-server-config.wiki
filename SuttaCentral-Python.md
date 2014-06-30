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

## 6. Setup Nginx

If Apache serves content on port 80, disable the relevant configuration. Or remove Apache (it is not used).
If Nginx is not installed, install it:
```sh
sudo apt-get install nginx
```

Edit `/etc/nginx/nginx.conf` and update the Gzip Settings section to permit pre-compressed static (gzip_static) and also to compress fonts.

```nginx
	##
	# Gzip Settings
	##

	gzip on;
        gzip_static on;
	gzip_disable "msie6";

	gzip_vary on;
	gzip_proxied any;
	gzip_comp_level 6;
	gzip_buffers 16 8k;
	gzip_http_version 1.1;
	gzip_types text/plain text/css application/json application/x-javascript text/xml application/xml application/xml+rss text/javascript image/svg+xml application/x-font-ttf font/opentype;
```

Create `/etc/nginx/sites-available/sc-production`:

```nginx
server {
  listen 80;
  server_name www.suttacentral.(com|net);
  return 301 http://suttacentral.net$request_uri;
}

server {
  listen 80;
  server_name suttacentral.net;
  access_log /var/log/nginx/sc-production-access.log;
  error_log /var/log/nginx/sc-production-error.log error;
  client_max_body_size 10M;
  
  location /(google72279c04d64c1bfa.html|BingSiteAuth.xml) {
    alias /home/sc-production/webmaster/$1;
  }

  location /fonts/nonfree/ {
    valid_referers none blocked suttacentral.net *.suttacentral.net;
    if ($invalid_referer) {
      return 403;
    }
  }
  
  # serve static files
  location ~ ^/(css/|files/|fonts/|img/|js/|404.html|apple-touch-icon.*\.png|favicon\.ico$|humans\.txt$|maintenance\.html|robots\.txt$) {
    root /home/sc-production/suttacentral/static;
    expires max;
  }

  location / {
    proxy_set_header Host $host;
    proxy_pass http://localhost:8086;
  }
}
```

Create `/etc/nginx/sites-available/sc-staging`:

```nginx
server {
  listen 80;
  server_name staging.suttacentral.net;
  access_log /var/log/nginx/sc-staging-access.log;
  error_log /var/log/nginx/sc-staging-error.log error;

  root /home/sc-staging/suttacentral/static;
  
  # Prevent robots on the staging site.
  location = /robots.txt {
    alias /home/sc-staging/suttacentral/static/norobots.txt;
  }

  # Prevent hotlinking to nonfree fonts
  location /fonts/nonfree/ {
    valid_referers none blocked staging.suttacentral.net *.staging.suttacentral.net;
    if ($invalid_referer) {
      return 403;
    }
  }

  # serve static files
  location ~ ^/(css/|files/|fonts/|img/|js/|404.html|apple-touch-icon.*\.png|favicon\.ico$|humans\.txt$|maintenance\.html|robots\.txt$) {
    root /home/sc-staging/suttacentral/static;
    expires max;
  }

  location / {
    proxy_set_header Host $host;
    proxy_pass http://localhost:8087;
  }
}
```

Create symlinks for the above in sites-enabled and tell nginx to reload the configuration:
```sh
sudo nginx -s reload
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