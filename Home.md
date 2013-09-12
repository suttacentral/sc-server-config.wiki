# SuttaCentral Server Configuration Wiki

- [[Basics]]
- [[Apache Persona]]
- [[Git]]
- [[Wiki]]
- [[Bugzilla]]
- [[New Relic]]
- [[phpMyAdmin]]
- [[SuttaCentral Python]]
- [[SuttaCentral PHP]]
- [[SuttaCentral DB Dump]]
- [[SuttaCentral Old]]
- [[SuttaCentral Django]] *Defunct*

## Local Wiki

To read/edit this documentation locally, make sure you have [Git](http://git-scm.com/downloads) and [Ruby](https://rvm.io/rvm/install) installed, and then:

```sh
sudo apt-get install -y libxslt1-dev libxml2-dev # Ubuntu only
cd path/to/working/directory
git clone git@github.com:suttacentral/sc-server-config.wiki.git
cd sc-server-config.wiki
bundle # installs the required Ruby gems
gollum # starts the wiki server
```

You can browse and edit the wiki at <http://localhost:4567>.
