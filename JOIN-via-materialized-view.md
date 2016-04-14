![image](https://github.com/LunarBaseEngin/LunarBase/blob/master/images/Logo_db_50_50.png)JOIN is a logical operation that links multiple models(tables) together to export a user specified business data view. But few No-sql database has JOIN capability. LunarBase supports JOIN via denormalizing columns from multiple models to an extra view table storage for any complex data illustration. 

This extra view called ["materialized view"](https://github.com/LunarBaseEngin/LunarBase/wiki/Eventual-consistency), known as a traditional methodology to accelerate query speed. RDBM systems always have their own materialized view solutions.  

For simplicity, we use one table to represent one data model. The following example is a common scenario in an e-commerce site: users have profiles and users purchase products. Then we have two data models: user and order. The task for demonstration is quite simple but not straightforward: list top 100 the most popular products (with at least 4 stars popularity) purchased by all the users who are aging from 25 to 35.

records in order model are in this pattern:  
```
{name=jackson, payment=500, product=phone, popularity=5}  
{name=raphael, payment=1500, product=TV, popularity=3}  
{name=jackson, payment=45, product=book, popularity=4}  
```  

while records in user model is like:  
```
{name=jackson, age=28}  
{name=raphael, age=45}  
{name=michale, age=30} 
{name=julia, age=22} 
......
``` 

A straightforward method is JOINing two tables: select all the popular products from order table, and filter each of them by user' age from another table. If we select out the top 100 products, we still have to query user table 100 times to check it out the age range. This procedure has a terrible performance, not a database friendly way.

A materialized view just builds an redundant data table, which denormalizes user columns into each of his order like this:  
```
{view_name=jackson, view_payment=500, view_product=phone, view_popularity=5, view_age=28}  
{view_name=raphael, view_payment=1500, view_product=TV, view_popularity=3, view_age=45}  
{view_name=jackson, view_payment=45,view_ product=book, view_popularity=4, view_age=28} 
...... 
```  

All the columns is with a prefix "view_", it could be any at your convenience.  

That's it. Materialized view doubles the storage space but greatly speed up the data query. To execute the same task, we just need to select from this view where ```"popularity >= 4 and (25 <= age <= 35)"```, with both columns have correctly built secondary index. It is two times database queries plus one time set intersection, which is a great advantage comparing the previous straightforward JOIN.

Normally, we run a back ground tread to build this view, keeping it up to date. In real applications, there may be tens, even hundreds of different views for variant business purposes. When your business is developing, you will build new views to satisfy new needs, and the old ones will be discarded. Once a user updates his profile, all the views related to him will be updated. His update may not be seen immediately. But eventually the data is consistent. We call it eventually consistency. 

LunarBase do not treat materialized view a black box to users. We left the choice to users to control how the view is built, what the program model is, and how it changes our way using a database. Consult chapter [Materialized view](https://github.com/LunarBaseEngin/LunarBase/wiki/Eventual-consistency) for further elaboration. 

 