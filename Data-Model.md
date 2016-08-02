WAL: Write a Log first when a write comitted.

records in the following simple formart:
```  
{name=jack, age=30, payment=500, date=20150728, description=["it's ok, i know it."]}  
{name=michael, age=25, payment=800, date=20150728, description=["LunarBase is a powerful database system."]}  
{name=frank, age=25, payment=1200, date=20150729, description=["I'm a honest man."]}  
{name=jackson, age=45, degree=master, address=somewhere, payment=2000, description=["great, it's free!"]}  
......
```

**name, age, payment, date** and all these alike are columns, programmers need no definition of the schema before inserting real data. The columns are searchable after invoke  
``` addSearchable(String column_name) ```  
or  
[``` addFulltextSearchable(String column_name)```](https://github.com/LunarBaseEngin/LunarBase/wiki/insert-to-search-engine)  
explicitly. Lunarbase build column storage for every column that is added. 


Records has a size limitation up to 32KB. Exceeding part of a record will be discarded.

Log system is first of all we implemented, every command user commits is recorded before execute real database operation:  
```
**succeed**@ insert: {name=jack, age=30, payment=500, date=20150728, description=["it's ok, i know it."]};  
**succeed**@ insert: {name=michael, age=25, payment=800, date=20150728, description=["LunarBase is a powerful database system."]};  
**succeed**@ insert: {name=jackson, age=45, degree=master, address=somewhere, payment=2000, description=["great, it's free!]"};  
```

**Schema Free**, all columns are added on demand. As what the example illustrates, name, age, payment, date appears when new records inserted. In future, the coming data may includes new columns like address, school, LunarBase recognizes these, and stores them automatically:  
```
property@ name, age, payment, date, degree, favorite......
```

**Remark**:  
Columns of a Data Application is the very first thing need to be clear when start to design and program in old days. But now, the data types variants much more frequently than before, no one has the ability to know the future category a bunch of data belongs to.

This is what the industry calls ** Scalability** and **Flexibility**, an advantage of NoSQL database.