For each case study there were several application scenarios.  Each was evaluated on both a Tesla 2075 as well as an Intel i7 CPU.  The results for each are shown below.

##Image Manipulation
In general, KFusion can provide significant performance boosts for this kinda of problem.  Image manipulation is data intensive and operates on shared data.   There were four test cases as detailed in [[Image Manipulation]] case study page going from low to high dependencies.

A quick summary of the results can be seen in the following table:

![](Image Results Tables.png)

The remaining graphs show the performance in each situation and compare CPU and GPU performance to manually fused kernels.
![](Image Manipulation GPU Speedup.png)

![](Image Manipulation GPU Manual vs KFusion.png)

In both cases we see a significant speedup and performance simililar tohand fused kernels.

![](Image Manipulation CPU Speedup.png)

![](Image Manipulation CPU Manual vs KFusion.png)

##Linear Algebra
With [[linear algebra]], there was a similar set of test cases.  The results of which are presented in the following table and graphs.  As dependency increases, the performance boost provided by KFusion decreases, but it's never worse than original unfused implementation.
![](Linear Algebra Results Table.png)

![](Linear Algebra GPU results.png)

![](Linear Algebra CPU results.png)

##Physics
![](Physics Results.png)