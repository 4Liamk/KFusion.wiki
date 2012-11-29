Linear algebra provides a case which proves that KFusion preserves the correctness of the application.  With image manipulation it can prove difficult to judge whether or not fused operations produce the same result as the unfused.  With Linear algebra, values can be directly compared and exact results can be confirmed.

##Linear Algebra Library Design
Building an OpenCL BLAS library allows for the common operations and datatypes present in linear algebra to be abstracted so the programmer does not have to deal with the internal semantics of every operation.  It also allows for the OpenCL details to be abstracted away making it easy for the end programmer to combine operations.

###Data Types
In terms of data types, I constructed three major ones: vectors, matrices and sparse matrices.  Vectors are set of $n$ values where $n$ is the size of the vector.  Matrices are $n$ by $m$ structures common in many applications such as signal processing and computer graphics.  Sparse matrices are a special case where the majority of the matrix's values are zero.  In this instance only the nonzero values are stored.

Each data type requires two sets of data: one set of values present on the host processor and one on the target device.  The data is lazily copied back and forth from the host and device and some additional information is kept on which piece of hardware has the current version of the data.

###Operations
In terms of operations, only a few are required in order to develop a library with a wide range of applications.  When dealing with image processing it helped to classify each operation by its dependencies.   The same behavior can be seen here, but I classify the operation in a more general case based on synchronization requirements.  Operations can require no synchronization or synchronization before or after execution or both.  I refer to synchronizing before and after as \emph{in} and \emph{out} respectively.

In this case there are only a few basic operations, but these are the bread and butter of linear algebra and can be used to build larger operations and applications.  Most solvers only require these operations.  One operation which is most likely missing is a matrix times matrix multiplication.  Likewise, an outer product or cross product operation would also be beneficial.

Looking into synchronization, most operations do not require it.  They operate on a single value of given data structure.  The exceptions are the dot product and the matrix vector multiplication.  The dot product requires a global reduction and produces a single value.  This means there are no longer have independent operations on parallel values.  This will require global synchronization at the end of the dot product kernel.  Therefore this is considered a synchronized out operation as synchronization must occur before the next kernel can begin.  When looking at the matrix vector multiplication, $Ax = b$, there is the opposite effect.  The entire value of the vector $x$ is required before the correct multiplication can be carried out.  This also requires a global synchronization before execution.  This creates the synchronized in requirement: fusion must halt at this function as the inputs must  be synchronized.  Fusion from here on out can be carried out as normal.

###Sample Applications
Much like with the image manipulation, I present three examples in increasing complexity and memory access requirements.  The first is a simple equation involving a few vectors, the second involves a series of vectors and the third involves a matrix multiplication and a set of vectors.

####Application 1: Simple Equation
The first example uses a minimum number of equations to show how fusion is possible within the realm of linear algebra.  The algorithm is shown in the following algorithm.  The micro-benchmark solves the Pythagorean theorem for thousands of values in parallel.

```
vector_mult(a2,a,a) - $a2 = a*a$
vector_mult(b2,b,b) - $b2 = b*b$
vector_add(c2 ,1,a2,1,b2) - $c2 = a2 + b2$
vector_sqrt(c,c2) - $c = sqrt(c2)$
```

While there are only a few operations present here, it is possible to see how they chain together and how fusing the kernels might improve performance.  Each operation is accomplished through SPMD parallelism.  Each element of the vectors will be operated independently in parallel.

####Application 2: Complex Equations: Distance Calculations
The next test uses a larger problem---calculating in the distance between a series of $x,y$ coordinates. The algorithm itself can be seen in the following algorithm.  This has significantly more data, intermediate results and reduces to a set of final outcomes.  There are still a small number of dependencies between operations and each element of the result vector can be computed in parallel.  Much like the previous, this is also a well suited algorithm for fusion.

```
vector_add(dx,1,x1,-1,x2)
vector_add(dy,1,y1,-1,y2)
vector_mult(dx2,dx,dx)
vector_mult(dy2,dy,dy)	
vector_add(c2,1,dx2,1,dy2)
vector_sqrt(c,c2);
```

In this case there are a series of intermediate products and a larger set of operations accessing more memory.  This provides a more complicated but well suited problem for fusion.

####Application 3: Matrix Equations: Initial Steps of Conjugate Gradient Solver
The final example is the initial few operations of the conjugate gradient algorithm.  The other major components of the conjugate gradient algorithm can also be fused, and this provides a representative example of several operations.

```
denseMult(b,A,x);
vector_add(r,1,b2,-1,b);
vector_add(p,1,r,0,r);
vector_mult(r,1,p,1,p);
```

In this case, there is a matrix vector multiplication and the memory I/O for this operation is difficult to mitigate, but KFusion can fuse the following operations resulting in one large mono-kernel.  This is effectively the worst case for fusion as the majority of I/O is not mitigated.  Likewise because a matrix vector multiplication requires some synchronization, it is always going to be difficult to mitigate the I/O present.  Also because most of the memory access associated with the matrix occurs within a loop, it becomes impossible to mitigate the I/O.