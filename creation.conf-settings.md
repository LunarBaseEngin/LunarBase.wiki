  
``` 
# ----------------#
# Global settings #
# --------------- #

root_path=/home/feiben/DBTest/  

database_name = RTSeventhDB

port = 30860

linux_X86_native_enabled = yes

multi_process_support_enabled = yes

# --------------------#
# End Global settings #
# ------------------- #

``` 
``` 
# ----------------#
# runtime tunable #
# --------------- #

# -------------------- memory ---------------------#
# -lunarDB uses parameters as left offset:         #
# -1 << $number .				   #
# -e.g. if bit_buff_length = 25,                   #
# -the real memeory consumes 1 << 25 = 32M bites,  #
# -db restart is required if one needs changes take#
# -effective immediatly                            #
# ------------------------------------------------ #

bit_buff_length = 15 

cache_blocks_in_memory = 8

cache_keys_in_memory = 8 

cache_records_in_memory = 12

# ---------------- concurrency --------------------#
# -db restart is required if user needs changes    #
# -take effective immediatly                       #
# ------------------------------------------------ #

internal_cache_concurrent_level = 17

ultimate_socket_concurrent_connections = 1000  

# --------------------#  
# End runtime tunable #  
# ------------------- #  
```

```