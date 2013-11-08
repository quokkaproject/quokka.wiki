# Authentication in MongoDB

In production server configure your MongoDB to require authentication.

1. enter in mongo concole

```
$ mongo
```

2. Create the admin database 

```bash
> use admin
> db.addUser('username', 'password')
```

3. Switch to your own database

```shell
> use quokka_db
> db.addUser('username', 'password')
```

4. Edit the MongoDb config file ```/etc/mongod.conf```

```
dbpath=/lib/data/db
logpath=/var/logs/mongod.log
logappend=true
bind_ip=127.0.0.1
port=27017
auth=true
```
The last line **auth=true** defines that the mongod will require user authentication.

5. Now restart the Mongo Service

```
service mongod restart
```

or if you are running on console

```
mongod --config /etc/mongod.conf
```

## Using A User: Authenticate

To “login” as a user you’ll need to authenticate, simply use …

```bash
> db.auth("admin", "Sup3rG00dP@azzword")
```

You can also authenticate via the command line using the mongo parameters below …

```bash
  -u [ --username ] arg username for authentication
  -p [ --password ] arg password for authentication
```

Changing Passwords

To change the password simply run the addUser command again with a new password.

```bash
> db.addUser("web", "wayGooderPass", true)
```
