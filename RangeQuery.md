Another kind of common query is range query. We want to know all our users that aging from 25 to 40, than we construct a ```QueryRange``` object, send it to ```DBTaskCenter```, and get the results.
 
To perform range query, user must turn on LunarMax real-time module. Consult [LunarMax](https://github.com/LunarBaseEngin/Application/wiki/Real-Time-Analysis:-LunarMax) for how to do it in detail.  

``` 
/*  
 * Step1: then construct a new range query   
 */   

QueryRange sq = new QueryRange("age", 25, 38);
LFuture<int[][]> result_ids = tc.dispatch(sq);

``` 

The return results is a two dimensional array that keeps the value-id pair:
```[25, 1],[25, 3],[26, 4],[27, 8],[29, 12],[32, 18],[39, 19],...```  
The first dimension is the values of all ```"age"```, while the second dimension is the record ids maintained internally by LunarBase.


```
/*
 * Step2: we have a result ids, which is 2 dimension:
 * result_ids1[0]: all the ages between 25 to 38
 * result_ids1[1]: all the records that match
 */
if(result_ids.get()!=null)
{
 LFuture<ArrayList<Record32KBytes>> results = tc.dispatch(new QueryRecs(result_ids.get()[1]));	
 tc.dispatch(new QueryResult(results.get()));
}
```
This source code is under the package of LCG.Examples, the [seventh example](https://github.com/LunarBaseEngin/Application/blob/master/src/LCG/Examples/Case7SearchRange.java).