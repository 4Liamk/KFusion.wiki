## Concurrency
In 2005, Herb Stutter put forth a paper *The Free Lunch is Over: A Fundamental Turn Toward Concurrency in Software*.  This work notes why we need a fundamental change toward concurrency.   For the longest time the clock speed of processors continued to increase and operations became more and more optimized.  Unfortunately this trend is over and we cannot expect CPU speeds to increase significantly.  What is increasing is the number of processors available and now even commodity systems are multi-core.  This has pushed concurrency into the forefront.

In order to continue to see performance gains in-line with hardware, software needs to become parallel.  There are a multitude of ways to achieve concurrency.  They can be generally broken down into two categories: task parallelism and data parallelism and while they are not mutually exclusive they are different approaches.  Task based parallelism involves executing several different tasks at once.  Data based parallelism involves breaking up a single task into many parallel computations based on data.  This can be considered SPMD parallelism: single process multiple data.

Significant work has been done to refine those two broad categories into more specific yet general techniques which can be applied to many parallel problems.  This includes pattern languages which can provide general solutions to wide variety of parallel problems.  Such languages include the *Our Pattern Language*(*OPL*) and *Pattern Library for Parallel Programing*(*PLPP*) developed by the Berkley par-lab including Tim Mattson.  The OPL is designed to allow for developers to navigate both high level and low level design decisions and focuses on forces which effect design decisions.  While they often focus on trade offs with potential implementations, they do not always focus on resulting software---which could harm modularity. 

There currently exist several technologies and languages to achieve parallelism.  At a high level, one can use multiple processes operating in parallel and communicating via message passing through standards such as MPI.  Each process can execute concurrently on the available hardware.  This has advantages and disadvantages.  The main benefit is each process has a separate memory space.  This prevents data conflicts and allows for the task to be distributed.  MPI is commonly used to achieve concurrency in clusters and supports point to point and as well as collective communication operations.  Synchronization is typically achieved through barriers which force all processes to reach a certain point before continuing.  

At a lower level there are many thread based technologies which allow for concurrency within the same address space.  This includes basic technologies such as Pthreads.  Pthreads are typically used to fork execution by executing functions in parallel.  Another interesting technology in this space is OpenMP which allows for parallelization through the insertion of single line pragmas into serial code.  There also exists various thread pooling libraries which attempt to mitigate the performance overhead caused by launching a thread by maintaining a thread pool to which work is assigned.  The main advantage of a thread based approach is the reduced overhead and shared memory space.  Shared memory does create contention, but also allows for high performance systems as no communication is required.  Using threads as oppose to processes is a much more lightweight solution than using processes.  While we cannot achieve distributed computing with threads, threads are often used to achieve parallelism within a given a single system or a node of a larger cluster.

Finally at an even lower level there is SIMD parallelism (Single Instruction Multiple Data) which is entirely rooted in data level parallelism.  While others forms of parallelism attempt to execute more instructions, SIMD attempts to do more work with a single instruction.  This typically involves mathematical operations in which several values are concurrently loaded from memory, operated on and then stored in memory.  This is also often known as vectorization.  The number of values operated on in parallel typical coincides with the catch width of the hardware.  This means that most SIMD instructions are limited to hardware specific intrinsics and there are very few widespread portable implementations.  OpenCL shows potential as being a powerful data parallelism technology which allows for portable low level parallel code.

There are also other avenues which are used to achieve parallelism such as heterogeneous computing.  This includes GPGPU programming which leverages graphics processing units to achieve performance.  This is often beneficial because a given GPU can have several thousand cores capable of processing a staggering number of SIMD instruction in parallel.  Unfortunately bandwidth and latency can prove harmful in terms of performance as data must be transfered over a relatively slow PCI bus.

Leveraging parallelism allows us to maintain modularity in most---if not all---cases.  For instance, OpenMP requires no changes to the original code and there exists object oriented frameworks which leverage OpenCL.  This includes building object oriented libraries such as ViennaCL and initiatives such as Copperhead.  Copperhead allows for a high level code to be compiled into CUDA kernels and then run on GPUs.

Concerns with regards to concurrency that span the system.  Primarily we need to use the hardware to its full capacity.  This has led to design patterns which span levels of parallelism such as *Three Layer Cake* by Robison et al.  Three layer cake allows us to combine all three levels of parallelism previously mention: message passing, fork-join and SIMD.   This could make it difficult to build a modular system as the types of parallelism run into each other.  Primarily on how does one divide work between thread level parallelism and instruction level parallelism.

## Modularity
The software engineering community has continued to demonstrate that modularity is key to developing quality software.  Initial work in modularity includes Dijkstra's *THE multiprogramming system* and introduced a layer based modularity.  Upper layers could only depend on lower layers and this protected the rest of the program from implementation complexities.  This work was partially driven by the need to overlap I/O with computation in order to improve resource utilization.

Parnas' initial work in modularity set the foundation for decomposing a system into modules.  He reasoned that a system should be broken down by design decisions which were likely to change as oppose to execution path.  He also reasoned that this separation should be enforced by information hiding.  These criteria along with information hiding were designed to assist with software engineering challenges and prevent changes cascading through a given system.   Later Dijkstra continued along these lines, suggesting the model for developing programs in the 1970s was fundamentally broken.

Support for information hiding and data abstraction began to be supported in languages such as Simula and CLU.  These programs allows for operations to modify the state of the data, while keeping the internal structures hidden.  This way, a programmer can use a module without ever knowing the internal representation.  

Object oriented programming has since become a dominant paradigm in software design for several reasons.  Modular software is much easier to design and maintain.  A system can be broken down into components and each one can be designed and implemented independently.  Each module can be assembled into a complete system.  If a given component needs to be changed, it is isolated from the system and therefore can be altered without effecting the entire system.  Indeed modules can be replaced with completely different implementations as long as they maintain the same interfaces.  Object oriented programming is part of many major programming languages such as C++, C\# and Java.  They cover and wide variety of platforms and are used extensively to implement a wide variety of systems.

Aspect-oriented programming established that with the right language constructs, the benefits of modularity can be extended to include concerns that inherently span several modules in a system.  As aspects, these *crosscutting* concerns are no longer tangled within the codebase, and instead can be modularized using language extensions.  One area aspect oriented research has been touched upon, but not sufficiently is performance.  While one case study in 2011~\cite{DBLP:conf/compsac/LiuLA11} showed that aspect oriented programming did not cause a significant performance hit, few studies have looked into how to improve performance using aspects.
## OpenCL

## Performance Frameworks
OpenCL is a newly developed industry standard managed by the Khronos Group.  It aims to provide a single standard for programming a wide range of devices: CPUs, GPUs, various accelerators and other systems.  The idea follows previous standards, such as OpenGL, in order to provide a powerful interface for developers.  It gives the programmer a portable abstraction with which to access the underlying hardware.  OpenCL is my language for choice for this work.  It is extremely portable and produces performance that is similar to CUDA.  Using OpenCL allowed me to develop the codebase for GPUs, but also attain CPU results which will be discussed later in this work.

This section will cover the OpenCL execution mode, its units of functionality: the kernel, memory spaces and data-types.

###Execution Model
OpenCL supports SPMD parallelism with the addition of portable vector instructions.  Computation is accomplished by executing kernels on a target device.  Its execution model separates the execution between the *host* and the *device*.  The host is the general purpose hardware which acts as a platform for any number of OpenCL enabled devices.  The device is the target GPU, CPU or accelerator.  

Executing kernels is slightly more complicated than standard parallel programming as there are additional steps moving data to and from the device and executing the given kernels.  A typical OpenCL program will have this work-flow:
* Initiate OpenCL - Executed Once
    * Create an OpenCL shared memory context 
    * Initiate the OpenCL devices
    * Create OpenCL queues for each device
    * Compile OpenCL kernels for each device
* Transfer data from the host to the device
* Execute kernels over the data
* Transfer data from the device to the host

Kernels and memory transfers are assigned to an OpenCL queue and are either executed in order or asynchronously based depending on the current execution settings.

###Kernels
OpenCL is based on compute kernels which operate over a global work space.  OpenCL kernels are compiled at run time for the target device.  This ensures that the best compiler for the device is used.  It improves compatibility as well as ensures hardware specific optimizations are performed.  This does have a side effect of requiring runtime compilation which adds an additional level of complexity to a working OpenCL application. 

The code will sum up each of the elements in *v2* and *v1* in parallel.  In this case the global work space is the vector and the code present here is executed for each set of elements in the vectors.
Each output value will be computed in parallel.  Effectively, each element of the vectors gets its own thread.  Each instance also has a *global id* which can be used to carry out computations on the correct segment of data.  In this instance the global id is stored as *i*, this code operates much like a parallel *for* loop.

```
__kernel void vectorAdd(__global float* v1,
global float * v2, global float * v3)
{
   int i = get_global_id(0);
   v3[i] = v2[i] + v1[i];
}
```

Kernels provide the essential building blocks for OpenCL computation and are executed on any single computational device, such as  CPU or GPU.  They are queued over any given global works space. A workspace can have up to three dimensions.  The definition of a workspace can probably best be described as the limits of a $for$ loop or each element of a *foreach* loop.  Two or three dimensional workspaces are similarly analogous to a series of nested $for$ loops.  Problems that lend themselves well to 2D workspaces are ones which deal with images, matrices or other 2D structures.

###Work Groups
Kernels execute across a workspace and each element of the workspace also belongs to the global work group and the local work group.  Work group sizes are specific to the problem being solved, but also should compliment the underlying hardware.  For instance GPUs operate best when both the local and global work groups sizes are multiples of 64.  Multiplies of 64 produce an ideal mapping between the schedules work and the available hardware.   The global work group encompasses the entire problem set.  Each member of the global work group will execute the kernel code in parallel.

Each member of the global work group also belongs to a local work group.  Local work groups can be any size which divides the global work group size equally.  Essentially the global work group is composed of a set of local work groups which each contain a part of the global computation.  Members of a local work group share memory and execute on the same computational unit.  This becomes key for two reasons: shared memory and synchronization.  Members of a local work group can share information through *local* memory.  Synchronization is discussed in the next subsection.

###Synchronization
OpenCL provides an event based synchronization system to allow for correctly ordered execution of kernels.  Using events, we can build dependency graphs or task graphs and have OpenCL execute them in order.  Each kernel when launched can be set to wait on a list of events and also signal an event when completed.  This is perhaps best used when leveraging multiple devices. Within a single device, in order execution produces better results than event based synchronization.

Synchronization can also occur within kernels, but only within the same local work group.  Memory fence operations can be used to ensure that all global or local memory access has been flushed.  Barrier instructions require all threads to reach them before execution can continue.  Generally synchronization is detrimental to performance and it is much better to do more work and have less synchronization.

###OpenCL Memory Spaces
OpenCL uses a memory model with different levels of consistency, size and speed according to the following hierarchy: *global, constant, local* and *private*.  To provide context, these are briefly overviewed here, though we refer the reader to for a more complete treatment of related OpenCL concepts such as work groups and threads.

* **Global Memory** is the largest. Unfortunately it is also the slowest memory and accessing values from this memory space is costly.  This is similar to main memory in traditional models.  Accessing global memory incurs a significant cost as such global memory access should be kept to a minimum.  Global memory accesses should be consecutive across each member of the global work group.  Consecutive access will coalesce the memory access allowing for maximum load efficiency.  Global memory is roughly analogous to main memory.

* **Constant Memory** is smaller than global memory, but allows for caching.  This creates the opportunity for improved memory access under conditions where data can fit in constant memory and it is used more than once.

* **Local Memory** is faster than constant memory but smaller.  Kernels can quickly access local memory, much like a cache.  Though it can be painstaking for developers, GPU applications are typically designed to exploit this, as local memory can provide significant performance boosts relative to both global and constant memory.  Local memory is shared among members of the local work group.  Data can be loaded once, but used by many different kernels.

* **Private Memory** is the fastest memory and more akin to registers.  Each kernel has its own private memory.  It is fast, but extremely small.  Overusing private memory will cause it overflow into global memory.

It is important to use these spaces correctly in order to achieve performance.  Many highly tuned GPU applications explicitly manage data according to these constraints.  For instance, accessing data in local memory can be an order of magnitude faster than global memory and avoids issues such as *bank conflicts* which introduce overheads and can occur when accessing global memory.  When accessing global memory, it is also important to access values consecutively in order coalesce memory access and gain substantial advantages through pipelining.  Incorrectly using global memory can cause memory reads and writes to become serial, which will incur a significant performance penalty.

With these memory spaces it becomes best practice to load data from global memory only once, store it in either local or private memory and then write out the result a single time.  Local memory should be used whenever data can be shared.  Data can be asynchronously copied into local memory from global memory and this can significantly improve performance as well as act as a prefetching operation.

###OpenCL Memory Objects
OpenCL supports two memory objects: buffers and images.  Buffers are flat one dimensional objects which are passed into kernels as pointers.  They can be directly accessed using pointers and reside in global memory.  They are generally useful for most general data storage requirement.  They can be extremely large, so storing two dimensional buffers as one dimensional buffers is not out the question.

Images are two or three dimensional objects which cannot be accessed directly.  There are specific functions which read and write images.  An image must be defined as *read only* or *write only* meaning a kernel cannot both read and write to the same image.  This comes with several benefits.  Images can be present in texture cache---which is extremely fast---and are stored with two or three dimensional locality.  They are also cached.  This means accessing nearby points on an image can be extremely fast.  The main downside is the inability to read and write to the same image.  This can create intermediate products.
