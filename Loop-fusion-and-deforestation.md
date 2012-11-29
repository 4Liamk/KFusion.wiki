This work leverages two major optimizations: loop fusion and deforestation, which are often automated in terms of their application.  Loop fusion is used in imperative as well as parallel applications to improve memory locality.  Deforestation involves the transformation of code to eliminate intermediate data structures.   

Fusion often results in deforestation, as combining operations on traversals of data structures typically removes the need for intermediate results.    

Both of these transformations are used within the high performance computing community in order to improve performance.

###Loop Fusion
Loop fusion is a technique more common in functional languages, but has recently migrated to the field of concurrency.  The basic idea is simple: *for* loops are combined in order to improve data locality and parallelism.  

Combining loops improves parallelism because it reduces how often threads need to be branched off or assigned assigned work.  This reduces overhead.  Likewise allows hardware to better pipeline instructions as now each loop iteration contains the instructions of multiple separate loops.  This is beneficial as instruction caches can be leveraged and the latency which occurs when fetching instructions can be hidden.

Memory access is also improved.  Each value will be loaded once, operated on several times and then stored as oppose to if each loop is separate in which case data may be loaded and stored several times.  This allows for the use improved use of available data cache space.  Data locality is improved and threads will have to wait on I/O much less.  Likewise this improves hardware's ability to prefetch the next set of required data and also improves latency.

###Deforestation
Deforestation involves transforming programming to eliminate unnecessary trees.  In the case of this work, this idea can be applied to any and all unnecessary data structures and temporary variables that may occur when doing a series of operations.  This generally involves re-ordering or combining operations in order to remove unnecessary values.

The benefits from this come primarily from the reduced memory footprint.  If an application needs to access less memory, this will involve reduced data movement and improved memory locality.  This complements loop fusion as relevant data can be kept in cache longer---significantly improving performance.  Cutting out intermediate data structures will also remove the operations required to create, manipulate and delete them.  This will improve instruction cache and reduce other overheads.
