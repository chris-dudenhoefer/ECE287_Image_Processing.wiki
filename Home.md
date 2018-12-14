# ECE287 Image Processing
Chris Dudenhoefer, Ye Qiao
## Overview
For our project we built an image processing algorithm capable of reading a 200x200 8-bit color image stored to ROM, processing and manipulating the image through various filters, and displaying the image to a computer monitor. Filters include 3 preset kernel convolution filters, a preset color inversion algorithm, and a custom kernel filter that sets kernel values based on user input. The algorithm was written with verilog, implemented on an Altera DE2-115 board, and displayed using VGA.

## Background Information and Planning
### Basics of Kernel Convolution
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

## Design

###
![](https://i.imgur.com/f3bS062b.jpg)
![](https://i.imgur.com/GhSHN8B.jpg)

Challenges

## Results
When complete, our algorithm effectively stored and processed the image with the following filters:
### Identity
![](https://i.imgur.com/bhlHdb1.jpg)
### Brighten
![](https://i.imgur.com/h4TggeA.jpg)
### Gaussian Blur
![](https://i.imgur.com/CM3s4zZ.jpg)
### Invert
![](https://i.imgur.com/xfXMATc.jpg)
***
As well as our custom kernel function which can be seen in our demo video (click on image):

[![IMAGE ALT TEXT](https://i.imgur.com/QeWpsKZ.jpg)](https://youtu.be/2ujU9qDhLFA "ECE287 Final Project- Image Processor")






    
