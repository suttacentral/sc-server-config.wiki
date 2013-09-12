# Git

Install the packages:

```sh
apt-get install -y git-core gitolite gitweb highlight
```

## Setup Gitolite

Create a `git` user:

```sh
adduser \
    --system \
    --shell /bin/bash \
    --gecos 'git version control' \
    --group \
    --disabled-password \
    --home /home/git \
    git
```

Copy your personal SSH public key to `/home/git/me.pub`.

As the `git` user, setup `gitolite`:

```sh
su - git
gl-setup me.pub
```

Edit `/home/git/.gitolite.rc`, change `$REPO_UMASK = 0077;` to `$REPO_UMASK = 0027;`.

Change some file permissions:

```sh
usermod -a -G git www-data
chmod g+r /home/git/projects.list
chmod -R g+rx /home/git/repositories
```

## Setup GitWeb

Edit `/etc/gitweb.conf`:

```php
# path to git projects (<project>.git)
$projectroot = "/home/git/repositories";
...
# syntax highlighting
$feature{'highlight'}{'default'} = [1];

$projects_list_description_width = 60;
```

Comment out `/etc/apache2/conf.d/gitweb`:

```apache
# See sites-available/gitweb
#
#Alias /gitweb /usr/share/gitweb
#
#<Directory /usr/share/gitweb>
#  Options FollowSymLinks +ExecCGI
#  AddHandler cgi-script .cgi
#</Directory>
```

Create `/etc/apache2/sites-available/gitweb`:

```apache
<VirtualHost *:80>
  ServerName git.suttacentral.net
  CustomLog ${APACHE_LOG_DIR}/gitweb-access.log combined
  ErrorLog ${APACHE_LOG_DIR}/gitweb-error.log
  DocumentRoot /usr/share/gitweb

  Alias /gitweb /usr/share/gitweb
  <Directory /usr/share/gitweb>
    Options FollowSymLinks +ExecCGI
    AddHandler cgi-script .cgi
    Order allow,deny
    Allow from all

    AuthName "SuttaCentral Git"
    AuthType BrowserID
    Require userfile /etc/apache2/persona/valid-users
    AuthBrowserIDAuthoritative on
    AuthBrowserIDCookieName sc_gitweb
    AuthBrowserIDVerificationServerURL "https://login.persona.org/verify"
    ErrorDocument 401 "/login/"
  </Directory>

  Alias /login /etc/apache2/persona/gitweb-login
  <Directory /etc/apache2/persona/gitweb-login>
    AuthBrowserIDCookieName sc_gitweb
    AuthBrowserIDVerificationServerURL "https://login.persona.org/verify"
    AuthBrowserIDSubmitPath "/login/submit"
  </Directory>

</VirtualHost>
```

Create `/etc/apache2/persona/gitweb-login/index.php`:

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://login.persona.org/include.js" type="text/javascript"></script>
<title>SuttaCentral phpMyAdmin Authentication</title>
<style>
#notice {
  margin: 100px auto 0 auto;
  width: 300px; 
  text-align: center;
  font-size: 40px;
  -webkit-transition: all 0.5s ease-in-out;
  transition: all 0.5s ease-in-out;
}
#notice.go {
  -webkit-transform: scale(2,2);
  transform: scale(2,2);
}
</style>
</head>
<body>
<p id="notice">SuttaCentral phpMyAdmin<br>
<a href="#" onclick="doLogin(); return false">
<img width="95" height="25" src="https://developer.mozilla.org/files/3969/plain_sign_in_blue.png"></a></p>
<form method="GET" action="/phpmyadmin-login/submit" id="loginform">
<input type="hidden" name="assertion" id="assertion">
<input type="hidden" name="returnto" id="returnto" 
   value="<?php if (isset($_SERVER["REDIRECT_URL"])) echo $_SERVER["REDIRECT_URL"]; else echo "/"; ?>">
</form>
<script>
function doLogin()
{
      navigator.id.getVerifiedEmail(function(assertion) {
              document.getElementById("assertion").value = assertion;
              document.getElementById("loginform").submit();
      });
}
window.onload = function() {
  document.getElementById("notice").className = 'go';
}
</script></body></html>
```


Add `gitweb` as an Apache site and restart Apache:

```sh
a2ensite gitweb
service apache2 restart
```

## Additional Documentation

- <http://gitolite.com/gitolite/g2/pictures.html>
- <http://blog.countableset.ch/2012/04/29/ubuntu-12-dot-04-installing-gitolite-and-gitweb/>
