Before we actually insert any real data into the database, we have to create our first table, 

```
String db_root = "/home/feiben/DBTest/RTSeventhDB";  
DBTaskCenter tc = new DBTaskCenter(db_root);    
String table = "order";  
		
tc.getActiveDB().createTable(table);   
tc.getActiveDB().openTable(table);  
```

The table we created is "order", ```createTable(...)``` and ```opentable(...)``` are two interfaces exposed to add new table into database. If you restart your DB instance, ```DBTaskCenter``` will open all the tables that created before. You need no manually open any of them one by one. 

In non-relational database language, a table may be known as a model. In LunarBase context, one table may contain records with properties describing a purchase like ```userID```, ```payment```, ```product ```, ```timestamp```..., while another table is a model of user specific properties like ```userID```, ```name```, ```age```, ```favorite_color```, ```degree```, ```last_login_time```. The two table link each other with the ```userID``` column.

LunarBase enables multi-dimensional relational analysis, although it is a no-sql database system. We will talk about JOIN-like operations, denormalization, materialized view later, see how LunarBase handles these advanced features.   