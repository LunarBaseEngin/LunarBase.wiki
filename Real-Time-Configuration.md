Before creating a database, user should edit the ```creation.conf``` file to add the properties needed in real time analysis.

Or after the database is created, open the configuration file and find the location where to turn on the real time mode under the ```"real time mode"``` section.   

Even in run-time, if you want some properties to be loaded for analysis, then close the database, set ```rt_mode``` = ```on```, add new properties in the field ```rt_analysable```, and open database again, LunarMax is running. 

 
```
# ---------------- real time mode ------------------------- #
# rt_analysable is the properties that is for real time     #
# searching, calculation, grouping or anything else in      #
# data analytics.                                           #
# Must in format: data_type:property_name,...               #
# rt_mode can be on or off. if it is off,                   #
# rt_analysable and rt_threads will be disabled.            #
# --------------------------------------------------------- #

rt_mode = on
rt_analysable = string:name, int:payment, int:age, string:product
# order of how index building.
rt_order = 7

# for float data: 0 for integer, 1 for 0.1, 2 for 0.01, 3 for 0.001, and so on.
rt_precision = 3

# threads for real time computation.
# Concerning performance, rt_threads+ internal_cache_concurrent_level
# will never exceeds the threads that OS can provide.
# One property with one thread gives the best performance.

rt_threads = 4
```

As the comments tell us, set ```rt_mode``` = ```on```, and list all the properties of your database which are needed to be computed in real time. In this example, they are ```name, payment, age, product```: ```rt_analysable = string:name, int:payment, int:age, string:product```.

All the properties must in the format of a data type (```string```, ```int```, ```float```) followed by property names. We will support more data types soon.

Leave ```rt_order```, ```rt_order``` and ```rt_threads``` the default values if you do not have special needs. If you have a high performance server equipped with 48 cpu cores, you should increase ```rt_threads``` for a best concurrent real time computation. 

The properties listed in ```rt_analysable``` are quite similar to the primary index of a normal database, but they are different. Primary index will never allow duplicated keys, but ```rt_analysable``` properties can. For instance, you may search all the records that have ```payment=300```, LunarMax returns a records list. But if treat ```payment``` a primary key, only one record belongs to the key ```payment=300```.   