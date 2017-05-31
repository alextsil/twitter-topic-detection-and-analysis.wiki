### Shell queries
- db.tweets.**count()**
- db.tweets.**find**({lang : {$not: /^en$/}}).count()
- db.tweets.**remove**({lang : {$not: /^en$/}})
### Backup - Restore db
- mongodump --db twitter -u root -p <password> --authenticationDatabase admin --out /home/user/mongoBak