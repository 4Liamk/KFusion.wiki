KFusion leverages annotations to collect information about which kernels are executed and then fuses them using a source to source transformation process.

KFusion operates on three different levels and has two major processes: Analysis and Synthesis.  During the Analysis phase, the annotations are examined and data is collected.  During the synthesis, this data is used to create new functions and kernels as well as replace the old functions.

##Annotations
See [Annotations](https://github.com/4Liamk/KFusion/wiki/Annotations) for more information.

##Analysis
KFusion starts analysis at the library level, then reads in the kernel information and finally the application level info.

###Library Level Analysis
At the library level, KFusion goes through the given OpenCL library and collects information about each functions synchronization requirements.  These details will create breakpoints in the fusion process.

For each function KFusion collects:
* Synchronization requirements
* All pre-OpenCL operations (setup) 
* The OpenCL operations (kernel arguments executions)
* The post-OpenCL operations

###Kernel Level Analysis
At the kernel level KFusion collects I/O information as well as any immovable instructions.  In end for each kernel it has:
* inputs
* outputs
* immovable instruction

###Application Level Analysis
Finally at the application level, KFusion finds the functions within the fusion regions and begins to group them based on synchronization requirements.  

Starting at the beginning of a fusion region, KFusion collects a list of all the functions.  Should it reach a synchronized function, it will save that current list as a set of functions to be fused and start again.  Depending on if a function is input or output synchronized there will be different breakpoints.

This is perhaps best expressed in pseudo-code:
```
list = []
fusions = []
For each function in fusion region:
   if(function has synchronized input):
      fusions.append(list)
      list = []
   list.append(function)
   if(function has synchronized output):
      fusions.append(list)
      list = []
```

##Synthesis
Synthesis starts at the application level and works it's way down.

###Application Level
At the application level, KFusion collects the previously grouped functions and combines them to create a new function call.  The arguments are combined, duplicates are removed and the arguments are then mapped to a series of unique names.

The new function call's name is a combination of the component function calls.

For a quick example:
```
 #pragma startfuse
 resize(dash2 , dash2->width*1.1 , dash2->height*1.1);
 toHSV(dash2);
 colorize(dash2,.20);
 toRGB(dash2);
 RGBinvert(dash2);
 #pragma endfuse
```
becomes:
```
 resize_toHSV_Colorize_toRGB_RGBinvert(dash2 , dash2->width*1.1 , dash2->height*1.1, .20);
```

###Library Level Synthesis
At the library level, functions are combined.  The arguments are mapped to unique names:
```
dash2 --> arg_1
dash2->width*1.1 --> arg_2
dash2->height*1.1 --> arg_3
0.20 --> arg_4
```
Then each function is duplicated and the argument names are replaced with the unique mappings.  The functions variables are renamed based on these assignments in order to ensure that different invocations of the same function are semantically unique.

Then the functions statements are combined in groups, pre-statements, post-statement and OpenCL statements.  The OpenCL calls are a special case, there are two major types:
* kernel argument statements which set the arguments for a given kernel
* kernel enqueue statement which actually executes these kernels

KFusion combines these statements into _kernel invocations_ which keeps track of which kernels are executed with which arguments.

In the end, KFusion has a set of these.  They are combined into a single kernel invocation.  This has the minimum number of arguments from the superset.  At this point KFusion creates a statement which executes a new kernel based on the previous invocations. 

###Kernel Level Synthesis
Finally KFusion creates the new kernel which is required by the library.  This is perhaps the most interesting part of the process.

KFusion starts by duplicating each kernel executed and using the argument mappings replaces the argument names.  Then each variable is renamed to reflect the unique execution of the kernel.  

At this point KFusion has a collection of kernels with unique variable names and IO information.  At this point KFusion constructs a dependency tree.

Example of it can be seen on the [Tree Construction Page](Tree Construction and Fusion).

The tree is constructed bottom up starting at the last executed kernel and matches inputs and outputs.  Collapsing the tree involves matching the root nodes load operations with the parent node's store operations.  When a match is found, the global load and store is replaced by a local assignment --- which the compiler should eliminate.  Then in order to further improve performance, asynchronous operations are rearranged to overlap communication and computation.

##End Result
With the addition of 2 pragma's, a new kernel and function are created.  These amortise the costs of the each component kernel and function.  This result is available in the new source code and can be viewed by the programmer for the purposes of further optimization and understanding.