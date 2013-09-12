# Wiki

Install the dependencies for `rvm`:

```sh
apt-get install -y \
  bash curl patch bzip2 ca-certificates gawk \
  g++ gcc make libc6-dev patch openssl ca-certificates libreadline6 \
  libreadline6-dev curl zlib1g zlib1g-dev libssl-dev libyaml-dev \
  libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev autoconf libc6-dev \
  libgdbm-dev libncurses5-dev automake libtool bison pkg-config libffi-dev
```

Create a new user called `wiki` with an `SSH` key:

```sh
adduser \
  --shell /bin/bash \
  --gecos 'Wiki Generator' \
  --disabled-password \
  wiki

sudo -u wiki -H ssh-keygen \
  -t rsa -b 2048 -N '' \
  -f /home/wiki/.ssh/id_rsa
```

Add the `wiki` user with `R` permissions to the `wiki` repository in `gitolite-admin`.
You can get the public key from `/home/wiki/.ssh/id_rsa.pub`.

As the `wiki` user, install `rvm` and Ruby 1.9:

```sh
curl https://raw.github.com/wayneeseguin/rvm/master/binscripts/rvm-installer | bash -s stable
source ~/.bashrc
rvm install 1.9.3
```

As the `wiki` user, get the initial repository and generate the site:

```sh
git clone git@git.suttacentral.net:wiki.git
cd wiki
bundle
gollum-site generate
```

Create the file `/home/wiki/update.sh` for user `wiki:wiki` with permissions `0755`:

```sh
#!/bin/bash

set -e

(
  flock -en 200
  echo "Updating wiki.suttacentral.net..."
  source $HOME/.rvm/environments/ruby-1.9.3-p392\@scwiki
  cd $HOME/wiki
  git pull --quiet
  bundle --quiet
  gollum-site generate
) 200> $HOME/update-lock
```

Create the file `/home/git/repositories/wiki.git/hooks/post-receive` for user `git:git` with permissions `0750`:

```sh
#!/bin/bash

sudo -u wiki -H /home/wiki/update.sh
```

Run `visudo` as `root` and add the following entry:

```
# git can run as wiki to update the wiki
git ALL = (wiki) NOPASSWD: /home/wiki/update.sh
```

Create the file `/etc/apache2/sites-available/wiki`:

```
<VirtualHost *:80>
  ServerName wiki.suttacentral.net
  CustomLog ${APACHE_LOG_DIR}/wiki-access.log combined
  ErrorLog ${APACHE_LOG_DIR}/wiki-error.log
  DocumentRoot /home/wiki/wiki/_site
  RedirectMatch ^/$ /Home.html
  <Directory /home/wiki/wiki/_site>
    Order allow,deny
    Allow from all
  </Directory>
</VirtualHost>
```

Enable it and reload `apache`:

```sh
a2ensite wiki
service apache2 reload
```
