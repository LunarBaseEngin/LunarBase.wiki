In order to support the natural language search for tons of text contents, we call 
```
String table = "sales";
String column = "feedback";
db_instance.getTable(table).addFulltextSearchable(column);
``` 
Then records that contain the column data will be indexed into an inverted table.

The fulltext search in Lunarbase is quite similar to the query language of Mysql.  

```  
String table = "sales";  
String query = "feedback against(\" keyword1, keyqord2 + keyword3\")";  
ArrayList<Record32KByte> result = db_instance.queryFulltext(table, query);    
```   

```against``` is the retained keyword of the query grammar. ```Comma(,)```, ```space```, and ```plus(+)``` stand for the binary logical relationship among keywords respectively as: or, or, and.
 

For natural languages other than English, user shall implement his own tokenizer that parses the text into entities, words, names etc. Seek how to do it under this package of full-text search. 
