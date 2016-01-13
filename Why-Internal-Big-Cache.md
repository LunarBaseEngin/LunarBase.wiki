When you have your business website online, the application level cache, say redis or memcached, for hot data is always applied. The general process is simple:  

```
step 1: seek in cache if the data you want is in there;  
step 2: if yes, get it, return it to client;  
step 3: if not, seek in database, return it to client if exists,  
and add it to cache for future use;  
```

This pattern solves the problem of performance, but transfer the cost of design and maintenance to the applications. Two major problems are:
```
1. How the cache knows the underlying data in storage is changed by other threads?  
```
One solution is to set an expire time, say 30 seconds. But apparently it is not agile and is a resource wast for a high frequency cache update.  

```
2. Data consistency.  
```  
It is tricky. On the application level, data come to db in one order, while may in a reverse order they come to cache. Application programmers have to leverage some mechanism, say blocking message queue, to keep the order consistent, therefor the data will be consistent.  

These are challenges in application design and development, and of course, cost in cash and time.

LunarBase has the internal big off-heap cache that maintain the consistence for applications. The only thing user should do is to tell LunarBase how many records you need to be cached:
```
/*
 * this means 1 << 21 = 2 millions records will be in cache. 
 */
cache_records_in_memory = 21  

```     

Internal LRU strategy is applied to wipe out cold data. At present, we have no support for other strategies.