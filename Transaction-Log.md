In creation.conf file, there are two important variables ```full_index_mode``` and ```rt_mode```. Their default values are:  

```
full_index_mode = off
rt_mode = on
```

If both of them are turned off, LunarBase becomes transaction log. You can only query records by their ids. 