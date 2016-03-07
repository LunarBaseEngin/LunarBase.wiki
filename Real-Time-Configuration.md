Before creating a database, user should edit the ```creation.conf``` file to add the properties needed in real time analysis.

Or after the database is created, open the configuration file and find the location where to turn on the real time mode under the ```"real time mode"``` section.   

Even in run-time, if you want some properties to be loaded for analysis, then close the database, set ```rt_mode``` = ```on```, add new properties in the field ```rt_analysable```, and open database again, LunarMax is running. 

 
```
# ---------------- real time mode ------------------------- #
# rt_analysable is the properties that is for real time     #
# searching, calculation, joining, grouping and anything in #
# data analytics.                                           #
# Must in format: data_type:property_name,...               #
# rt_mode can be on or off. if it is off,                   #
# all rt_* variables will be disabled.                      #
# --------------------------------------------------------- #

# full_index_mode will be officially supported  since version 1.0.
full_index_mode = off

rt_mode = on
rt_analysable = string:order.name, int:order.payment, int:order.age, string:order.product

# The memory page size of your system. For most cases, it is 4K = 1<<12 bytes
rt_mem_page_size = 12

# maximum page table entries. Default is 4K = 1<< 12.
# Each entry manages 1024 pages, with page size of 4096 bytes.
# LunarMax internal has 16 tables, 
# hence by default, the maximum 256GB = 16 * 4096 * 1024 * 4096 memory can be used. 
# 
# If rt_virtual_mem_enabled is turned off, LunarMax acquires memory directly from OS, 
# and will never use extra swap space to extend the physical memory. The OS takes the responsibility 
# to swap in-and-out hot and cold pages. In this mode, LunarMax has no controll of 
# how many memory will be used, and will race memory resource with other services 
# running on the same server.
# 
# If rt_virtual_mem_enabled is on, LunarMax takes the controll of memory consumption.
# For example, set rt_max_memory = 28, then at most 256MB = 1 << 28 physical memory will be used. 
# Theoretically on a 64-bit machine, virtual memory has no limitation. 
# We strongly suggest locating the swap space (by rt_vm_swap) on a SSD device for quick page exchange.
 
rt_virtual_mem_enabled = on
rt_max_memory = 28
rt_max_virtual_pte = 12
rt_vm_swap = /home/feiben/DBTest/Swap

# for float data: 0 for integer, 1 for 0.1, 2 for 0.01, 3 for 0.001, and so on.
rt_precision = 3

# threads for real time computation.
# Concerning performance, rt_threads+ internal_cache_concurrent_level
# will never exceeds the threads that OS can provide.
# One property with one thread gives the best performance.

rt_threads = 4

```

As the comments tell us, set ```rt_mode``` = ```on```, and list all the columns of your database which are needed to be computed in real time. In this example, they are ```name, payment, age, product```: ```rt_analysable = string:name, int:payment, int:age, string:product```.

All the columns must in the format of a data type (```string```, ```int```, ```float```) followed by columns names. We will support more data types soon.

Leave ```rt_order```, ```rt_order``` and ```rt_threads``` the default values if you do not have special needs. If you have a high performance server equipped with 48 cpu cores, you should increase ```rt_threads``` for a best concurrent real time computation. 

The columns listed in ```rt_analysable``` are quite similar to the primary index of a normal database, but they are different. Primary index will never allow duplicated keys, but ```rt_analysable``` properties can. For instance, you may search all the records that have ```payment=300```, LunarMax returns a records list. But if treat ```payment``` a primary key, there is only one record allowed to have the key ```payment=300```.   

# Use SSD as a cheaper memory  

LunarMax has its own virtual memory system, using extra disk space as virtual memory in case the physical memory of a server is not sufficient.  

There are two modes we support:   
Turning ```rt_virtual_mem_enabled = off```, then LunarMax acquires memory directly from OS. 
The OS takes the responsibility to swap in-and-out hot and cold pages between main memory and system swap space. 
In this mode, LunarMax has no control of how many memory will be used, and will race memory resource with other services 
running on the same server.  

If your site has a high traffic and your server has many services consuming memories, we may suggest you turn on ```rt_virtual_mem_enabled = on```. 

In this mode, user can specify the maximum physical memory shall be allocated, and if the data increasing needs more, 
LunarMax swaps cold pages to its own swap space (```rt_vm_swap = /home/feiben/DBTest/Swap```). 
The maximum physical memory is well managed in this mode.

Set rt_max_memory = 28, then at most 256MB = 1 << 28 physical memory can be allocated. Which means LunarBase has no 
resource race against other services. 

We strongly suggest user to locate the swap space on a SSD device for quick virtual memory data exchange.