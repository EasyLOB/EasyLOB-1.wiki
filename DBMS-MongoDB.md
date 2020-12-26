## Contents

**:package: [DBMS Contents](https://github.com/EasyLOB/EasyLOB-1/wiki/DBMS)**

1. [Server](#server)
1. [Client Shell](#client-shell)
1. [Client GUI](#client-gui)
1. [Commands](#commands)

[MongoDB](https://www.mongodb.com)

### Server

localhost:27017

```
"C:\Program Files\MongoDB\Server\3.2\bin\mongod.exe" --dbpath C:\MongoDB
```

### Client Shell

```
"C:\Program Files\MongoDB\Server\3.2\bin\mongo.exe"
```

### Client GUI

[Robomongo](http://www.robomongo.org)

### Commands

[MongoDB Commands](https://docs.mongodb.com/manual/reference/mongo-shell)

**Database (of Collections)**

Command|Description
---|---
SHOW|Show databases
CREATE or USE|Select current database
DROP|Drop current database

**Collections (of Documents)**

Command|Description
---|---
SHOW|Show collections
CREATE|Create collection
DROP|Drop collection
SELECT|Find documents

**Examples**

```
show dbs
use mydb
show collections
db.createCollection(people)
db.people.drop()
db.people.insert({name:"John",age:30})
db.people.find()
db.people.find({name:"John",age:30})
db.people.find({$or:[{peopleId:{$lt:10}},{name:{$eq:"John"}}]})
db.people.find({$or:[{peopleId:{$lt:10}},{name:{$eq:"John"}}]})
db.people.find().pretty()
db.people.findOne({name:"John"})
db.people.findOne({name:"John"},{_id:false,name:true,age:false})
db.grades.find().sort({student_id:1,score:1}).limit(12)
db.grades.find().sort({student_id:1,score:1}).limit(16)
```
