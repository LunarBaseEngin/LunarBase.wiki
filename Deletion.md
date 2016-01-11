/*  
 * Step 2: then construct a new Deletion task   
 */   
 int rec_tobe_deleted = 5999;  
 Delete del_task = new Delete(rec_tobe_deleted);  
 LFuture<Boolean> succeed = tc.dispatch(del_task);  
		