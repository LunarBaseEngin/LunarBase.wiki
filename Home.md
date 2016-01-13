Welcome to the LunarBase Engin wiki!

LunarBase engine targets to a document-oriented and [real time analysis](https://github.com/LunarBaseEngin/Application/wiki/Real-Time-Analysis:-LunarMax) enabled database engine, managing 2 billions records for one db instance, where each record has a size limitation up to 32k bytes. By simple calculation, 64 TB data for one db can be stored and queried via LunarBase.

LunarBase includes a [MMU(Memory Management Unit)](https://github.com/LunarBaseEngin/Application/wiki/Memory-Management:-LunarMMU), administrators are enabled to configure a big direct memory to cache hot data for quick access. In addition, LunarMMU generates no memory fragments after billions of allocation/free operations. It is not only cost effective, but also much more important for data consistency and invalidation, if applications have no choice but independent outer cache solutions. Consult [why internal big cache](https://github.com/LunarBaseEngin/Application/wiki/Why-Internal-Big-Cache) for a detail discussion on this subject.   

Any incoming data is persisted immediately and then LunarBase put it into cache managed by MMU as a hot data. It is reasonable since the latest data will be visited again soon till it is swapped out of the memory by LRU strategy.

For records stored, user queries any property-value pair as a key for those records satisfied. Queries are ```"payment=300", "payment=300 AND age=25"```, or something like these. All basic functionalities are maintained by LunarBase. You just insert records and query them as above. Quite simple.

LunarBase integrates the [LunarMax](https://github.com/LunarBaseEngin/Application/wiki/Real-Time-Analysis:-LunarMax) real time engine. Consult chapter "[real time computation](https://github.com/LunarBaseEngin/Application/wiki/Real-Time-Analysis:-LunarMax)" for its mechanism and usage.

These features together make LunarBase your best choice for your forever-online business.  

Knowledge base can be found here: https://github.com/LunarBaseEngin/Application/blob/master/LunarBase%20--%20A%20database%20engin%20for%20managing%20very%20large%20amounts%20of%20data%20--%20EN%20--V0.8.pdf