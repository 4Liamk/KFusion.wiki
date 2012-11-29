This page details the construction and fusion of a set of OpenCL kernels as carried out by KFusion.  It's possible to see how the tree is built and finally collapsed.  This is how KFusion accomplishes loop fusion as well deforestation.

The end result is a mono-kernel which amortises memory access costs.

An example set of functions and IO can be seen here:
![A list of example IO for a set of functions](exampleIOlist.png)

If they are executed right to left, this will generate the following tree:
![A resulting Tree](treeConstruction.png)

Finally, this tree will be collapsed in the order shown here:
![Collapsing the Tree](fusionexample2.png)