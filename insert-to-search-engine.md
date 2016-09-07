Real applications have the strong requirement that columns are searchable by specified keywords, we have to turn on the ```search_engine_mode ``` and use ```LunarTable.addFulltextSearchable("column_name")``` to tell the engine which column shall be tokenized and indexed for keyword search.

Here is an example what a record with rich natural language content is:
```
records[0] = "{name=jackson, score=50, comment=[\"jackson purchases 50 phones, is it true?,,if it is, please report it  \"]}"; 
```

It is maybe a content collected from a sales system, and the sales representative hopes to search the "comments" that 
how many records have mentioned about ```"phone"```. Then it is the scenario of search engine good at.

```
  String db_root = "/home/feiben/DBTest/RTSeventhDB";
		
  		LunarDB l_db = LunarDB.getInstance();
  		String table = "profile";
		
  		/*
		   * Step 1: construct an object of a records array, 
		   * the column, which is going to be indexed by lunarbase search engine, 
		   * is in such a format: column_name=[\" column content here... ]\"
		   */
  		String[] records = new String[4];
  		records[0] = "{name=jackson6, score=50, comment=[\"jackson6 purchases 50 phones, is it true?,,.  \"]}"; 
		  records[1] = "{name=John6, score=95, comment=[\"John6 purchases 250 tvs, it is confirmed \"]}"; 
  		records[2] = "{name=Rafael6, score=75, comment=[\"Rafael6 has a complain submitted, and this is the 10-th time. Shall be    answered.  \"]}"; 
  		records[3] = "{name=tobedeleted, score=95, comment=[\"tobedeleted, this record is not real, shall be deleted.  \"]}"; 
  

	 
  		l_db.openDB(db_root);
				
		  if(!l_db.hasTable(table))
  		{	
    			l_db.createTable(table); 
			    l_db.openTable(table);
    			LunarTable tt = l_db.getTable(table);  
   
					
			    /*
			     * Step 2: add the column "comment" to lunarbase search engine.
			     */
    tt.addFulltextSearchable("comment");
		 
			 
			    /*
			    			 * Step 3: insert records. LunarBase will tokenize the column "comment", 
			 			    * and build index on it for further key word search.
						     * 
						     * In this case, we has another searchable column "name" as well. 
			     * What we can search on this column is the queries 
			 			    * like "name=steve jackson", "name=jay", "payment=500" only. 
			 			    * 
			 			    */
			    			for(int i=0;i<20 ;i++)
			    			{
							      l_db.insertRecord(table, records);
							      System.out.println(i + "-th round succeed!");
			    			}  

```

After insertion, we search by keyword "phone":

```				 
    FTQueryResult result = l_db.queryFullText(table, "comment", "purchases",0);
		
						    if(result.resultCount() == 0)
    		{
        			System.out.println("no results found");
			        l_db.closeDB();
        			return;
    		}  

			    int top_n =1000;
		    ArrayList<Record32KBytes> recs = result.fetchRecords(top_n);
				
			    for(int i=0 ;i<recs.size() ;i++)
		    {
        			System.out.println(recs.get(i).getID() + ": "+recs.get(i).recData());
    		}
				  
						    if(l_db!=null)
						    {
							      l_db.save();
							      l_db.closeDB(); 
						    }  
		}
```

