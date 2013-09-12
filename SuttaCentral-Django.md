# SuttaCentral Django

**Note: This is currently not implemented.**

### Dependencies

Install packages and dependencies:

```sh
apt-get install -y python-software-properties
add-apt-repository -y ppa:fkrull/deadsnakes
apt-get update
apt-get install -y build-essential python python-setuptools \
  python-dev python3.3 python3.3-dev \
  libmysqlclient-dev libapache2-mod-wsgi
```

Install `virtualenv` and `virtualenvwrapper`:

```sh
easy_install virtualenv
easy_install virtualenvwrapper
```

### User Setup

Create the two users `sc-staging` and `sc-production` with SSH keys:

```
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

Logged in as `sc-staging` and `sc-production`, setup `virtualenvwrapper`:

```sh
mkdir ~/.virtualenvs
echo 'export WORKON_HOME=$HOME/.virtualenvs' >> ~/.bashrc
echo "source `which virtualenvwrapper.sh`" >> ~/.bashrc
source ~/.bashrc
```

### Database Setup

Create two passwords for the `sc_staging` and `sc_production` MySQL users. Then, create the databases using MySQL `root`:

```mysql
CREATE DATABASE sc_staging CHARACTER SET utf8;
CREATE USER sc_staging@localhost IDENTIFIED BY '...';
GRANT ALL PRIVILEGES ON sc_staging.* TO sc_staging@localhost;
FLUSH PRIVILEGES;

CREATE DATABASE sc_production CHARACTER SET utf8;
CREATE USER sc_production@localhost IDENTIFIED BY '...';
GRANT ALL PRIVILEGES ON sc_production.* TO sc_production@localhost;
FLUSH PRIVILEGES;
```

### Apache Configuration

Create `/etc/apache2/sites-available/sc-staging`:

```apache
<VirtualHost *:80>

  ServerName staging.suttacentral.net
  DocumentRoot /var/www

  WSGIScriptAlias / /home/sc-staging/suttacentral/suttacentral/wsgi.py

  <Directory /home/sc-staging/suttacentral/suttacentral>
    <Files wsgi.py>
      Order deny,allow
      Allow from all
    </Files>
  </Directory>

  Alias /robots.txt /home/sc-staging/suttacentral/staticroot/robots.txt
  Alias /favicon.ico /home/sc-staging/suttacentral/staticroot/favicon.ico
  Alias /static/ /home/sc-staging/suttacentral/staticroot/

  <Directory /home/sc-staging/suttacentral/staticroot/static/>
    Order deny,allow
    Allow from all
  </Directory>

</VirtualHost>
```

Do the same for `sc-production`.

### Code setup

As `sc-staging` and `sc-production`, create a `virtualenv` environment:

```sh
mkvirtualenv -p `which python` suttacentral
cdvirtualenv
echo 'cd $HOME/suttacentral' >> bin/postactivate
```

As `sc-staging` and `sc-production`, clone and setup the repository:

```
cd $HOME
git clone git@git.suttacentral.net:suttacentral-test.git suttacentral
workon suttacentral
pip install -r requirements.txt
cp suttacentral/settings_example.py suttacentral/settings.py
cp suttacentral/wsgi_example.py suttacentral/wsgi.py
```

Edit `suttacentral/settings.py` and `suttacentral/wsgi.py` accordingly.

As `sc-staging` and `sc-production`, setup the database and static files:

```sh
workon suttacentral
python manage.py syncdb
python manage.py collectstatic --noinput
```
