In order to delete a record, user must know its internal record id. That id can be queried via ```getID()``` function exposed by ```Record32KBytes``` object.  

```
/*  
 * Step 2: then construct a new Deletion task   
 */   
 int rec_tobe_deleted = 5999;  
 Delete del_task = new Delete(table, rec_tobe_deleted);  
 LFuture<Boolean> succeed = tc.dispatch(del_task);  		
```

Then we check if it has been deleted correctly:  
```
/*  
 * Step 3: check if succeed.  
 */  
 if(succeed.get())  
 {  
    QueryLatestN after_delete = new QueryLatestN(10);  
    LFuture<ArrayList<Record32KBytes>> recs_after_delete = tc.dispatch(after_delete);  
    for(int i=0;i<recs_after_delete.get().size();i++)  
        System.out.println(recs_after_delete.get().get(i).getID() 
                           + ":" + recs_after_delete.get().get(i).recData());  		
  }  
``` 