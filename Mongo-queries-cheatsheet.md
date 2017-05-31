### Login to shell
- mongo -u root -p --authenticationDatabase admin
### Shell queries
- use twitter
- db.tweets.**count()**
- db.tweets.**find**({lang : {$not: /^en$/}}).count()
- db.tweets.**remove**({lang : {$not: /^en$/}})
### Backup - Restore db
- ftp://snf-755277.vm.okeanos.grnet.gr/pub/
- mongodump --db twitter -u root -p password --authenticationDatabase admin --out /home/user/mongoBak
- mongorestore --db twitter /path/to/DataBaseName (downloaded un-tared)