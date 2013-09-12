# SuttaCentral DB Dump

As `sc-production`, make a directory for the dumps:

```sh
mkdir $HOME/db-exports
```

As `sc-production`, create the script `/home/sc-production/create-db-export`:

```sh
#!/bin/bash

mysqldump -u sc_production -p'...' sc_production | gzip -9 > $HOME/db-exports/sc-latest.sql.gz
```
As `sc-production`, run it:

```sh
/home/sc-production/create-db-export
```

As `sc-production`, add a cron job with `crontab -e`:

```
0 10 * * * /home/sc-production/create-db-export
```

As `root`, add to `/etc/apache2/sites-available/sc-production.conf`:

```apache
  Alias /db-exports /home/sc-production/db-exports
  <Directory /home/sc-production/db-exports>
    AllowOverride none
    Order allow,deny
    Allow from all
    Options Indexes
  </Directory>
...
```

As `root`, reload Apache:

```sh
service apache2 reload
```

The database should be available at <http://suttacentral.net/db-exports/sc-latest.sql.gz>.
