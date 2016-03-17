In [JOIN via materialized view](https://github.com/LunarBaseEngin/Application/wiki/JOIN-via-materialized-view), we discuss the lower efficiency of direct query and filter, and introduced materialized view as a solution. And we know there is a latency in updating a view when a user updates his profile.   

In a view this user may have hundreds of products purchased:  

``` 
{name=jackson, payment=500, product=phone, popularity=5, age=28}  
{name=jackson, payment=1500, product=TV, popularity=3, age=28}  
{name=jackson, payment=45, product=book, popularity=4, age=28} 
{name=jackson, payment=5, product=soap, popularity=5, age=28} 
......
```

When he changes his age from 28 to 29 in table user, which is quick, all his hundreds of orders in view must be updated. Maybe there is hundreds of disk visitation, so always we use back ground threads to finish this task.

This extra view is for data query only. Any changes of a user must firstly update his record in the original user table, where stores the origin latest data, and then we notify the back ground thread to update all the related view. LunarBase executes this process strictly, otherwise the view may have inconsistency data.   

Visualization of this process is as below:    
```
update 1: get record from user table;   
update 1: user changes his age from 28 to 29 in table user;  
update 1: finishes;  
update 1: notifies the view thread to update related records;  
update 1: finishes;  
update 2: get record from user table;
update 2: user changes his name from "jackson" to "jackson senior";  
update 2: finishes;  
update 2: notifies the view thread to update related records;  
update 2: finishes;  
...  
```    
If any disorder occurs, then update 2 may cover the change of update 1, and finally we have a user "jackson senior" with age 28! Or if we select user data from a view to update, then there is no guarantee that the data will be consistent, since the original user table may already has a new version.  

