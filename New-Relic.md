# New Relic

```sh
wget -O /etc/apt/sources.list.d/newrelic.list http://download.newrelic.com/debian/newrelic.list
apt-key adv --keyserver hkp://subkeys.pgp.net --recv-keys 548C16BF
apt-get update
apt-get install -y newrelic-sysmond
nrsysmond-config --set license_key=...
/etc/init.d/newrelic-sysmond start
```
