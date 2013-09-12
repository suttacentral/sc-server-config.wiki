# phpMyAdmin

Install the package:

```sh
apt-get install -y phpmyadmin
```

Choose `apache2` at the webserver prompt.
Choose `<No>` at the configuration prompt.

Remove the default `phpmyadmin.conf` symlink and restart apache:

```sh
rm -f /etc/apache2/conf.d/phpmyadmin.conf
touch /etc/apache2/conf.d/phpmyadmin.conf
service apache2 reload
```

Add a `sc_admin` user to MySQL with limited permissions using MySQL `root`:

```mysql
CREATE DATABASE sc_admin CHARACTER SET utf8;
CREATE USER sc_admin@localhost IDENTIFIED BY '...';
GRANT SELECT, INSERT, DELETE, UPDATE ON sc_production.* TO sc_admin@localhost;
FLUSH PRIVILEGES;
```

Edit `/etc/phpmyadmin/config-db.php` and set `$dbuser`, `$dbpass` and `$dbname` using the above credentials.

Edit `/etc/phpmyadmin/config.inc.php` and change the following settings in the first block of settings:

```php
...
$cfg['Servers'][$i]['auth_type'] = 'config';
...
//$cfg['Servers'][$i]['controluser'] = $dbuser;
$cfg['Servers'][$i]['user'] = $dbuser;
//$cfg['Servers'][$i]['controlpass'] = $dbpass;
$cfg['Servers'][$i]['password'] = $dbpass;
...
$cfg['Servers'][$i]['AllowNoPassword'] = TRUE;
```

Modify `/etc/apache2/sites-available/sc-php`:

```apache
...
  Alias /phpmyadmin-login /etc/apache2/persona/phpmyadmin-login
  <Directory /etc/apache2/persona/phpmyadmin-login>
    AuthBrowserIDCookieName sc_phpmyadmin
    AuthBrowserIDSubmitPath "/phpmyadmin-login/submit"
    AuthBrowserIDVerificationServerURL "https://login.persona.org/verify"
  </Directory>

  Alias /phpmyadmin /usr/share/phpmyadmin
  <Directory /usr/share/phpmyadmin>
    AllowOverride none
    Order allow,deny
    Allow from all

    AuthName "SuttaCentral phpMyAdmin"
    AuthType BrowserID
    Require userfile /etc/apache2/persona/valid-users
    AuthBrowserIDAuthoritative on
    AuthBrowserIDCookieName sc_phpmyadmin
    AuthBrowserIDVerificationServerURL "https://login.persona.org/verify"
    ErrorDocument 401 "/phpmyadmin-login/"

    Options FollowSymLinks
    DirectoryIndex index.php
    AddType application/x-httpd-php .php
    php_flag magic_quotes_gpc Off
    php_flag track_vars On
    php_flag register_globals Off
    php_admin_flag allow_url_fopen Off
    php_value include_path .
    php_admin_value upload_tmp_dir /var/lib/phpmyadmin/tmp
    php_admin_value open_basedir /usr/share/phpmyadmin/:/etc/phpmyadmin/:/var/lib/phpmyadmin/
  </Directory>

  <Directory /usr/share/phpmyadmin/libraries>
    Order Deny,Allow
    Deny from All
  </Directory>
  <Directory /usr/share/phpmyadmin/setup>
    Order Deny,Allow
    Deny from All
  </Directory>
  <Directory /usr/share/phpmyadmin/setup/lib>
    Order Deny,Allow
    Deny from All
  </Directory>
...
```

Create `/etc/apache2/persona/gitweb-login/index.php`:

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://login.persona.org/include.js" type="text/javascript"></script>
<title>SuttaCentral Git Repository Authentication</title>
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
<p id="notice">SuttaCentral Git Repository<br>
<a href="#" onclick="doLogin(); return false">
<img width="95" height="25" src="https://developer.mozilla.org/files/3969/plain_sign_in_blue.png"></a></p>
<form method="GET" action="/login/submit" id="loginform">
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

Restart `apache`:

```sh
service apache2 restart
```
