## How to install MongoDB on Ubuntu (Digital Ocean)
https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-14-04


## Log into server:
ssh demo@107.170.60.133
(Ask Josh for PW)


MongoDB quick tutorial:  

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