Real time mode will consumes more memory than normal mode. Since on rt mode, LunarMax tries to load data structure into main memory by its internal ```lmalloc```, a thing quite similar to the Linux default implemented malloc.

If there are no sufficient memory to use, ```lmalloc``` uses external disk space for data swapping. Of course data in memory is compressed. We have an estimation of memory consumption for you:

```
one property, e.g. int:payment, and each record has size limitation up to 32 KB:  
1M records (with size up to 32GB) needs from about 25M to 35M memory space  
10M records (with size up to 320GB) needs from about 250M to 350M memory space  
100M reords (with size up to 3200GB) needs from about 2500M to 3500M memory space  
...
```

More properties definitely needs more memory space, but linearly. You shall prepare a server with 100GB memory if you will have billions of records to compute in real time.