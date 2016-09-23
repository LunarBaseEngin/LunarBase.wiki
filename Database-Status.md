```LunarDB.getStatus()``` returns the current status of this db instance. The enumeration of status is:  
```
onWaiting: database is waiting for any API invocation;    
		onCreating: is creating an new database, specified by creation.conf;    
		onClosing: _database is closing now;    
		onOpening: _database is opening now;    
		closed: _database has been closed;    
		onReading: _database is in reading records, or executing a query;    
		onWriting: _database is writing records, or building index, or any other job of writing;    
		onDeleting: _ database is deleting some records now;    
		onUpdating: _database is updating some records now;    
		onRecovery: _database recovery from possible damages;   
  
```