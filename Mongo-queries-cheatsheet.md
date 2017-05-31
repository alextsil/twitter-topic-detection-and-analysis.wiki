db.tweets.**count()**
db.tweets.**find**({lang : {$not: /^en$/}}).count()
db.tweets.**remove**({lang : {$not: /^en$/}})