In creation.conf file, there are two important variables ```full_index_mode``` and ```rt_mode```. Their default values are:  

```
/*
 * full_index_mode will be officially supported since version 1.0
 */
full_index_mode = off
rt_mode = on
```

If both of them are turned off, LunarBase becomes transaction log. In this case, you can only query records by their ids. 