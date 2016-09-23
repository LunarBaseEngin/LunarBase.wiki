```LunarDB.getStatus()``` returns the current status of this db instance. The enumeration of status is:  
```
onWaiting: _database is waiting for any API invocation;  _
		onCreating,_ is creating an new database, specified by creation.conf;_  
		onClosing, _database is closing now;  _
		onOpening, _database is opening now;  _
		closed, _database has been closed;_  
		onReading, _database is in reading records, or executing a query;_   
		onWriting, _database is writing records, or building index, or any other job of writing_;  
		onDeleting, _ database is deleting some records now_;  
		onUpdating,  _database is updating some records now_;  
		onRecovery,  _database recovery from possible damages_; 
  
```