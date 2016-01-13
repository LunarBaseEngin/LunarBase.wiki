When you have your business website online, the application level cache, say redis or memcached, for hot data is always applied. The general process is simple:  

```
step 1: seek in cache if the data you want is in there;  
step 2: if yes, get it, return it to client;  
step 3: if not, seek in database, return it to client if exists, and add it to cache for future use;  
```


