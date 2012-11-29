(I totally see now, create the outline first and then let wiki magic take care of the rest)

In order to evaluate KFusion, I used 3 different case studies covering: 
* [[Image Manipulation]] ([source](http://github.com/4Liamk/KFusion/tree/master/imagMan))
* [[Linear Algebra]] ([source](http://github.com/4Liamk/KFusion/tree/master/lclblas))
* [[OpenCL Physics]] ([source](http://github.com/4Liamk/KFusion/tree/master/physics))

##Image Manipulation
To evaluate the KFusion prototype, I developed an OpenCL image manipulation library.  It is intended work as a standard OpenCL API which leverages a layer of abstraction to separate the low level implementation details from the applications-specific operations.  A variety of libraries have been developed which have this model such as ViennaCL~\cite{vienna}.  Such libraries are becoming popular, bringing OpenCL performance to various domains, without requiring domain experts to become OpenCL experts.

