Real time computation is becoming imperative in this big data era. For analyzing big throughput data stream, people want a quick result, not a tedious weekly waiting as what out-dated database systems do in old ways. 

The computer hardware development empowers the ability of real time computation. Memory price keeps dropping. Now in a small size data center, server has 32GB memory is very common, and that gives us big room to design efficient in-memory data structure to perform real-time analysis.
  
LunarMax is the real time model integrated in LunarBase that provides extremely quick calculation for any of your data. Any hot part of properties specified like ```rt_analysable = string:name, int:payment, int:age, string:product```, are kept an in-memory compressed copy, so that any computation has no disk latency. You will load any data on demand. Since LunarBase is capable of managing 64TB data, and in most of the cases, not all dimensions are needed in  real-time, so LunarBase persistent all but load the hottest and what your specified in memory.

We talk about it in the following sectors, see how LunarMax greatly accelerate your business and simplify your IT environment:

[Configuration](https://github.com/LunarBaseEngin/Application/wiki/Real-Time-Configuration)

[memory consumption estimation](https://github.com/LunarBaseEngin/Application/wiki/Real-time-Memory-Consumption)

[data safety](https://github.com/LunarBaseEngin/Application/wiki/Data-Safety)

[One Big Memory VS. Cluster](https://github.com/LunarBaseEngin/Application/wiki/Big-Memory-VS.-Cluster)

High Availability