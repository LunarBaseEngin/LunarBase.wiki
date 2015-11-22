**Power consumption** is one of the biggest cost in running a data center. LunarBase optimized its key computation modules that are invoked frequently within the engine. These modules include: hard disk IO, memory alloc/free, File System Block management, Linear Hash storage, geo-hash computation.

The CPU workload is well managed. On the memory side, once LunarBase boots up, with correctly configured memory size, say 16GB, it is running with this constant resource, never grows. This means it does not compete resource with other services running on the same server.

**LunarMMU** produces no memory fragments no matter how long it is running, which means its alloc/free operation in constant complexity, will never slow down the operation system.