Records may coming from a network channel or a local invocation. LunarBase packs records into an internal object ```IncommingRecords(records_array)```, and send it to task center. Then default executor recognize this object and just save them to storage. Task center returns failure records, programmer must handle it himself. 

```
String db_root = "/home/feiben/DBTest/RTSeventhDB";  
DBTaskCenter tc = new DBTaskCenter(db_root);  

String table = "order";
		
tc.getActiveDB().createTable(table); 
tc.getActiveDB().openTable(table);
		
 		
/*  
 * Step 1: construct an object of a records array  
 */  
 String[] records = new String[6];  
 records[0] = "{name=jackson8, payment=500, age=36}";  
 records[1] = "{name=jackson9, payment=500, age=25}";  
 records[2] = "{name=John8, payment=600, age=36}";  
 records[3] = "{name=Rafael8, payment=600, age=36}";  
 records[4] = "{name=Rafael9, payment=700, age=25}";  
 records[5] = "{name=John9, payment=700, age=36}";  
 		
 /*  
  * Step2: dispatch it. LunarBase engine handles it.  
  */  
 tc.dispatch(new IncommingRecords(table, records));  
 tc.saveDB();  

```		