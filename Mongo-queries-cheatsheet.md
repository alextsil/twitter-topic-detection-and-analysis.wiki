### Login to shell
- mongo -u root -p --authenticationDatabase admin
### Shell queries
- use twitter
- db.tweets.**count()**
- db.tweets.**find**({lang : {$not: /^en$/}}).count()
- db.tweets.**remove**({lang : {$not: /^en$/}})
### Backup - Restore db
- sudo mongodump --port <port> --username <usn> --password <pwd> --authenticationDatabase <authdb> --db <db> --gzip --archive=/var/ftp/pub

- ftp://snf-755277.vm.okeanos.grnet.gr/pub/
- https://stackoverflow.com/questions/24439068/tar-gzip-mongo-dump-like-mysql