###Image Library Design

####Data Types
As the library is written in C, the primary data type is an _image_ struct which stores relevant information such as width/height and pixel values.  It needs to maintain a copy of the pixel values on the GPU and transfer the data from host to the device as needed.  I implemented a form of lazy copying  which ensures data is not transferred any more than necessary.  The other major data type is an image convolution matrix which stores the matrix required data for an image convolution on both the CPU and GPU and handles transfers between host and device.

####Operations
The representative set of library operations are standard image manipulation operations.  While I recognize that improved versions of these operations could be built by domain experts, they suit the purposes of this work when it comes to kernel fusion and provides a accurate representations of the costs of various types of operations.  They also provide various forms of dependencies which ultimately determines what can be done do in terms of kernel fusion.  I believe they accurately represent a generic set of data intensive parallel operations and that the findings from this case study will further generalize to other domains.

The types of operations can be grouped into three classes based on their dependencies:
* *Single Pixel Operations* are operations carried out for each pixel in the image.  These are also fairly essential operations.  With single pixel operations the library can convert between color spaces, greyscale and threshold, as well as more complicated operations like adjust color levels within an image.  In this case, there is only a single dependency which is an input pixel.

* *Binary Operations* are operations carried out on two images to produce a third.  Typically these operations are the standard mathematical ones, add, subtract, multiply and divide, but can be expanded to any operation which has two inputs and produces a single output.  In this case the key performance characteristic is that there are now two dependencies as both images need to be ready to create the third one.

* *Image Convolutions* are matrix operations on the pixels.  Typically a 3x3 or 5x5 convolution kernel is applied to groups of pixels in the image to generate each pixel in the output image.  These operations can be used to blur, sharpen or filter an image.  This is how basic edge detection is implemented and image convolutions cover a large array of image manipulation problems.  The key performance factor in this area is the need to operate on larger sets of values to produce each output value.  This introduces dependencies on at least nine previous values.  As such, Image convolutions require require synchronization before executing.  The alternative requires moving a large amount of operation from one kernel to the next in global memory or repeating a large number of operations.  This is generally not feasible.

OpenCL allows for a special image data type, which enables the use of normalized coordinates.  This means that some operations which would normally require synchronization---such as resizing an image---can avoid it. In the case of the resize, values are loaded using normalized coordinates and stored using the exact coordinates the final image size.  While this works well with images, other data types stored in the image format may require an operation like resize to be synchronized upon completion.

###Sample Applications
####Application 1: Low Dependency
The best case scenario in terms of possible gains is one that has few dependencies other than the preceding operations.  This means KFusion can really take advantage of fusing kernels.  The operations are all single pixel operations and this can be seen in the following algorithm:

```
Resize the image
Convert image to HSV color space
Colorize image to a specific color
Convert image to RGB color space
Invert image
```

In essence the best reason for combining the kernels in terms of performance is to reduce the memory I/O involved.  Each of these operations involves three steps:
* Load a single pixel
* Apply a given transformation
* Store that pixel

When there exists $n$ kernels executing consecutively, they will require $n$ loads and $n$ stores. In terms of this application scenario, that would be 5 loads and stores or ten global memory operations altogether.   But with KFusion it becomes possible to combine these operations and amortize these load/store costs.  This is shown here:.
```
Load pixel
Convert pixel to HSV
Colorize pixel
Convert to RGB
Invert pixel
Store pixel in new position with regards to the re-sized image
```

####Application 2: Medium Dependency
The average case scenario is one that involves more dependencies, but still allows for reordering to ensure efficient combination of operations.  This case involves a convolution as well as a binary operation between two images, as shown in the following algorithm:

```
Apply blur convolution to first image
Convert first image to HSV
Convert second image to HSV
Perform binary operation on both images storing the result in the first image
Convert first image to RGB
```

This represents a problem with dependencies and it becomes harder to effectively combine operations in order to improve performance.  It is still possible to combine them, but there will not be much of an improvement.  Primarily because even if kernels are combined, there will still be a significant amount of global load operations.

Looking at each operation independently it is possible to reason about the costs.  Each function requires a similar amount of I/O as in the best case, except for the convolution which requires accessing nine values and writing one, and the binary operation which requires reading two values and writing one.  

```
Asynchronously load convolution matrix into fast memory
Load second image pixel
Convert second image to HSV
Apply convolution to second image to produce result pixel
Convert result to HSV
Apply binary operation
Convert to RGB
Store result in first image
```

By combing the functions, KFusion manages to save some memory access and hides some of the latency associated with loading the convolution matrix.  This effectively demonstrates the fact that efficient data transfer is a tangled concern.   

####Application 3: High Dependency
The high dependency case involves two convolutions and very little overlap in computation leading to a smaller amount of fusion.  This provides a case where fusion should not make a significant performance increase as there are large number of operations which do not lend themselves to deforestation.  The algorithm and operations can be seen below:

```
Apply convolution to image 1
Apply convolution to image 2
Apply greyscale to image 1
Apply greyscale to image 2
Perform binary operation on both images
```

In this case there is not a large number of operations to chain together.  There are two disjoint operations which are brought together to create a single output value.  Nonetheless KFusion can take this bare-bones situation and produce a reasonable fusion scenario which may have a slight improvement over the original.  
The fused result can be seen in below:

```
Asynchronously load convolution matrix for first convolution
Asynchronously load convolution matrix for second convolution
Apply convolution to image 1
Apply greyscale to image 1
Apply convolution to image 2
Apply greyscale to image 2
Perform binary operation on both images
Store result
```

####Application 3: High Dependency and Low Fusion
In order to complete the spectrum, the highest dependency case represents a high amount of dependencies leading to very little fusion opportunity.  It is a bare-bones case where overlap is minimum, but the kernel needs to access a large number of values.  The algorithm and operations can be seen in the algorithms below:

```
Apply convolution to image 1
Apply convolution to image 2
Perform binary operation on both images
```

When combined we can achieve the following operations:
```
Asynchronously load convolution matrix for first convolution
Asynchronously load convolution matrix for second convolution
Apply convolution to image 1
Apply convolution to image 2
Perform binary operation on both images
Store result
```