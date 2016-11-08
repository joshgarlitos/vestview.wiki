## How to install MongoDB on Ubuntu (Digital Ocean)
https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-14-04


## Log into server:
ssh demo@107.170.60.133
(Ask Josh for PW)


## How to install MongoDB Compass (GUI for MongoDB):

1. Download MongoDB Compass: https://www.mongodb.com/products/compass
1. Install it on local machine
1. Connect to Vestview machine with the following settings:<br><br>
Hostname: vestview.com<br>
Port: 27017<br>
Authentication: None<br>
SSL: Off<br>
SSH Tunnel: Use Password<br>
SSH Hostname: vestview.com<br>
SSH Tunnel Port: 22<br>
SSH Username: demo<br>
SSH Password: Ask Josh for it<br><br>
(I would also save it as a favorite connection)


***

### MongoDB quick tutorial:  

to get stats on mongoDB do db.stats()  
to get list of commands do db.help()  

Definitions to know from relational to mongoDB  
Database -> Database  
Table -> Collection  
Tuple/row -> Document  
column -> Field  
Table join -> embedded documents  
primary key -> Primary key(this is a default key: key_id) 

To create/return to existing database:  
use DATABASE_NAME  
i.e: use twitter  
To check current database you’re in  
db   
Check databases list  
show dbs    

**Sharding(might be useful for large amounts of data):  
Storing data records across multiple machines, and it is able to meet the demands of data growth.  