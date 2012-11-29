#KFusion
A tool which re-modularizes OpenCL code at compile time to improve performance.  It combines kernels and functios in order to amortize memory access costs associated with bandwidth and latency.  It is aimed at GPGPU computing, but works for any platform OpenCL is capable of executing on.  KFusion allows a user to use simple pragmas to fuse functions and their underlying kernels.  This supports abstraction, but completes low level trasnformations in order to improve performance.

* [[KFusion Usage]]
* [[Background and Related Work]]
    * [[Concurrency]] 
    * [[Modularity]]
    * [[OpenCL]]
    * [[Performance Frameworks]]
* [[KFusion Transformation Overview]]
    * [[Annotations]]
    * [[Tree Construction and Fusion]]
* [[Case Studies]]
    * [[Image Manipulation]]
    * [[Linear Algebra]]
    * [[OpenCL Physics]]
* [[Evaluation]]
   * [[Quantitative Evaluation]]
   * [[Qualitative Evaluation]]