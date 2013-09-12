# Bugzilla

Install bzr and the Perl dependency packages:

```sh
apt-get install -y \
  bzr \
  libdatetime-perl \
  libdatetime-timezone-perl \
  libdatetime-format-dateparse-perl \
  libemail-mime-perl \
  libemail-send-perl \
  libmath-random-isaac-perl \
  libtemplate-perl \
  liburi-perl \
  libwww-perl
```

As `root` on MySQL, create a `bugzilla` database and user:

```mysql
CREATE DATABASE bugzilla;
CREATE USER bugzilla@localhost IDENTIFIED BY '...';
GRANT ALL PRIVILEGES ON bugzilla.* TO bugzilla@localhost;
FLUSH PRIVILEGES;
```

Create a `bugzilla` user:

```sh
adduser \
    --system \
    --shell /bin/bash \
    --gecos 'Bugzilla' \
    --group \
    --disabled-password \
    --home /home/bugzilla \
    bugzilla
adduser bugzilla www-data
```

As the `bugzilla` user, get the source:

```sh
cd $HOME
bzr co -r tag:bugzilla-4.4 bzr://bzr.mozilla.org/bugzilla/4.4 bugzilla
```

As the `bugzilla` user, create `localconfig`:

```sh
./checksetup.pl
chmod 640 localconfig
chgrp www-data localconfig
```

As the `bugzilla` user, edit `localconfig`:

```sh
...

$webservergroup = 'www-data';

...

$db_name = 'bugzilla';

...

$db_user = 'bugzilla';

...

$db_pass = '...';
```

As the `bugzilla` user, run `checksetup.pl` to complete the process:

```sh
./checksetup.pl
```

Be sure to add the new administrator information.

Back as `root`, add a `bugzilla` site to `/etc/apache2/sites-available`:

```apache
<VirtualHost *:80>
  ServerName bugs.suttacentral.net
  CustomLog ${APACHE_LOG_DIR}/bugzilla-access.log combined
  ErrorLog ${APACHE_LOG_DIR}/bugzilla-error.log
  DocumentRoot /home/bugzilla/bugzilla
  <Directory /home/bugzilla/bugzilla>
    Options +Indexes +ExecCGI +FollowSymLinks
    AddHandler cgi-script .cgi .pl
    DirectoryIndex index.cgi
    AllowOverride all
    Order allow,deny
    Allow from all
  </Directory>
</VirtualHost>
```
Enable it and restart `apache`:

```sh
a2ensite bugzilla
service apache2 restart
```

Visit <http://bugs.suttacentral.net/> and login as the administrator to finish setting up the installation.

`urlbase`: `http://bugs.suttacentral.net/`    
`maintainer`: `suttacentraldev@gmail.com`

## Install Persona Extension

As the `root` user:

```sh
apt-get install -y libjson-perl
```

As the `bugzilla` user:

```sh
cd $HOME
bzr co bzr://bzr.mozilla.org/bmo/4.2-dev bmo
cd bugzilla/extensions
ln -s ../../bmo/extensions/Persona .
```

Finally, log into [Bugzilla](http://bugs.suttacentral.net/) as an
administrator, and then...

1. Click on **Administration**.
2. Click on **Parameters**.
3. Click on the **Persona** tab.
4. Check **Reset** on both `persona_verify_url` and `persona_includejs_url`.
5. Click on **Save Changes**.
6. Click on **User Authentication** tab.
7. Change `user_info_class` to `Persona,CGI`.
8. Click on **Save Changes**.
