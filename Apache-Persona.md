# Apache Persona

Install the dependencies:

```sh
apt-get install -y apache2-prefork-dev cmake ruby libcurl4-openssl-dev
```

As a normal user, compile and install [yajl 2][1]:

```sh
cd $HOME
git clone https://github.com/lloyd/yajl.git
cd yajl
git checkout 2.0.4
./configure
make
sudo make install
```

As a normal user, compile and install [mod_browserid][2]:

```sh
cd $HOME
git clone https://github.com/mozilla/mod_browserid.git
cd mod_browserid
APXS_PATH=/usr/bin/apxs2 make
sudo APXS_PATH=/usr/bin/apxs2 make install
```

As `root`, create `/etc/apache2/mods-available/auth_browserid.load`:

```apache
LoadModule mod_auth_browserid_module /usr/lib/apache2/modules/mod_auth_browserid.so
```

Add any allowed email addresses to `/etc/apache2/persona/valid-users`.

[1]: http://lloyd.github.io/yajl/
[2]: https://github.com/mozilla/mod_browserid
