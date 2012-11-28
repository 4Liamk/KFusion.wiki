KFusion uses annotations at three distinct levels:
* Application Level
* Library Level
* Kernel Level

Application level annotations specify which functions are too be fused.  Library level annotations provide synchronization information and kernel annotations provide IO information.

###Application level Annotations
At the application level, a user can annotate which functions to fuse using 2 easy to use pragmas:
* #Pragma startfuse
* #Pragma endfuse

Any functions within this region will be combined using Kfusion.  This will produce a new function and new kernel which combines the functionality within the pragmas.  It's important to note, KFusion eliminates intermediate results and therefore will only produce the result of the last function fused.

An example of their use can be seen here:
```
 #pragma startfuse
 resize(dash2 , dash2->width*1.1 , dash2->height*1.1);
 toHSV(dash2);
 colorize(dash2,.20);
 toRGB(dash2);
 RGBinvert(dash2);
 #pragma endfuse
```

###Library Annotations
At the library level, functions need to be annotated with regards to synchronization.  This details if a function requires synchronized output.  

This involves a single pragma: 
* #pragma synchronize in | out

as shown here:
```
#pragma synchronize out
void vector_gpu_dot(Vector * a, Vector * other, TYPE &val)
{
   ...
}

#pragma synchronize in
void vector_copy(Vector * src, Vector * dest)
{
   ...
}
```
This determines if the function will be fused with the surrounding kernels.  This ensures safety and that functions will be correctly combined.  This makes it see the fusion pragma's can be used with no negative repercussions.

An example of a sync in operation is a matrix vector multiplication as each element of the vector will be required.

An example of a sync out operation is a dot product as it will reduce to a single value.

###Kernel Annotations
There are three kernel annotations.  
* #pragma immovable -- ensures an asynchronous operation will not be rearranged during optimization.
* #pragma load -- declares the next operation is a load instruction.  
* #pragma store -- declares the next operation is a store instruction.

as shown here:
```
__kernel void vmult(__global TYPE * c, const TYPE alpha, __global TYPE * a, const TYPE beta, __global TYPE * b)
{
	#pragma load
	int gid = get_global_id(0);

	#pragma load
	TYPE aVal = a[gid];

	#pragma load
	TYPE bVal = b[gid];

	#pragma load
	TYPE cVal;

	cVal = alpha*aVal*beta*bVal;

	#pragma store
	c[gid] = cVal;
}
```
The previous pragmas denote load and store operations.  These will be used to fuse kernels.  Fusion occurs by matching input and outputs in order to build a dependency tree.  The tree is collapsed by matching inputs to outputs.  Asynchronous instructions are rearranged and then the final result is output.  This amortizes costs and greatly improves performance - on par with hand fused kernels.

The immovable pragma prevents potentially destructive operations.