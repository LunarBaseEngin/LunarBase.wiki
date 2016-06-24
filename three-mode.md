Two variables decide how LunarBase runs. Before creation or in run time, user is enabled to turn on or off the two switches:  

As a transaction Logger, which is an append-only and transactional data recorder. User still can fetch records by internal hidden monotonic increasing ids, but for other search conditions, a logger will not support. The sequential write to spin-driver is faster than to solid state driver:  
```
search_engine_mode = off
rt_mode = off
```

As a real time database. Turning ```rt_mode``` on will boot up LunarMax engine for any real-time tasks. Details for this mode is in [chapter 3](https://github.com/LunarBaseEngin/Application/wiki/Real-Time-Analysis:-LunarMax):    
```
search_engine_mode = off
rt_mode = on
```

As a full indexed database, which means every property of any record is searchable.  With full indexed mode, LunarBase is easily going to be a search engine. Be noticed, this mode will not be stable until version 1.0 release. 
```
search_engine_mode = on
rt_mode = off
```

Both real-time and full indexed:  
```
search_engine_mode = on
rt_mode = on
```