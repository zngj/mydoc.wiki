mongod --dbpath=d:\dev\MongodbData

https://docs.mongodb.org/v3.0/tutorial/enable-authentication/
use admin
db.createUser(
  {
    user: "myUserAdmin",
    pwd: "abc123",
    roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
  }
);

mongod --dbpath=d:\dev\MongodbData --auth

mongo --port 27017 -u "myUserAdmin" -p "abc123" --authenticationDatabase "admin"

use admin
db.auth("myUserAdmin", "abc123" )


use xxlog
db.createUser(
    {
      user: "xxuser",
      pwd: "123456",
      roles: [
         { role: "readWrite", db: "xxlog" }
      ]
    }
)

mongo --port 27017 -u "xxuser" -p "123456" --authenticationDatabase "xxlog"
use admin
db.auth("xxuser", "123456" )
