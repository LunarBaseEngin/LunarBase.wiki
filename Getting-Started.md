Following the examples to get started. Runnable java examples are under the folder "https://github.com/LunarBaseEngin/Application/tree/master/src/LCG/Examples", clone this project to your desktop, and run it for yourself:

**## Case 0 CreateDB:  **
```
 String creation_conf = "/home/feiben/EclipseWorkspace/LunarBaseTutorial/creation.conf";  
 LunarDB.getInstance().createDB(creation_conf);  
 LunarDB.getInstance().closeDB();  
```
**## Case 1 Insert records and query: ** 
```
String db_root = "/home/feiben/DBTest/SeventhDB";  
DBTaskCenter tc = new DBTaskCenter(db_root);  
 		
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
 tc.dispatch(new IncommingRecords(records));  
 tc.saveDB();  
 		
 /*  
  * Step 3: Test query, see if they are correctly inserted,   
  * and if property-value pair can be retrieved.   
  */  
 QuerySimple sq = new QuerySimple("age", "36", 200);  
 tc.dispatch(sq);  
 		
 /*  
  * Step 4: Must not forget to shut down the db.  
  */  
 tc.shutdownDB();
```