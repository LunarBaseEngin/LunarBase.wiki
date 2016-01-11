In order to delete a record, user must know its internal record id. That id can be queried via ```getID()``` function exposed by ```Record32KBytes``` object.  

```
/*  
 * Step 2: then construct a new Deletion task   
 */   
 int rec_tobe_deleted = 5999;  
 Delete del_task = new Delete(rec_tobe_deleted);  
 LFuture<Boolean> succeed = tc.dispatch(del_task);  		
```