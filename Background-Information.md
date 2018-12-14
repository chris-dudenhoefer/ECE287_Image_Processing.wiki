## Background Information
### Basics of Image Processing
When images are displayed on computer monitors they can be broken down into individual pixels. Color photos have three color values per pixel- Red, Green, and Blue. These three colors are combined in different intensities to create the full color spectrum. Image files at there basis are simply lists of values designating the intensity of a given color in a given pixel. So as such, in order to manipulate or process an image, all you do is perform various computations with the values that designate color intensity. 

### Kernel Convolution
Kernel convolution is a method of image processing that involves manipulating the individual pixel values of an image by using an nxn "kernel" matrix (typically 3x3) to multiply corresponding values surrounding each pixel and then add them together and assign them to a particular pixel. The image below shows a kernel operation with a very simple kernel.

![](https://i.imgur.com/32VoQZ8.png)

this operation equates to assigning the center index a value of (40\*0)+(42\*1)+(46\*0)+(46\*0)+(50\*0)+(55\*0)+(52\*0)+(56\*0)+(58\*0). 
### Simple kernels
The most basic of all kernels is the identity matrix. When applied to an entire photo it returns the original photo. 

![](https://i.imgur.com/rjTJZwkb.png) 

If you increase the value of the identity matrix, it enhances the colors of the image, effectively brightening it. 

![](https://i.imgur.com/o5qWBwCb.png)

Another common kernel is the gaussian blur. This kernel uses the standard deviation to take an average of the surrounding values and apply it to the center.

![](https://i.imgur.com/zmoUxQNb.png)

For blurring kernels it is essential for the sum of all of the kernel values to equal 1 so this particular kernel must be divided by 16 in order to achieve the desired blur.

![](https://i.imgur.com/IOy28t6b.png)

Because kernel convolution requires 17 computations per pixel (9 multiplications and 8 additions), the total computational time when processing an entire image can be very large and inefficient. Various parallel computing process are commonly implemented through to simultaneously multiply each kernel value, allowing all kernel multiplications to be made in a single clock cycle rather than 9.