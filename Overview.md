# ECE287 Image Processing
Chris Dudenhoefer, Ye Qiao
## Overview
For our project we built an image processing algorithm capable of reading a 200x200 8-bit color image stored to ROM, processing and manipulating the image through various filters, and displaying the image to a computer monitor. Filters include 3 preset kernel convolution filters, a preset color inversion algorithm, and a custom kernel filter that sets kernel values based on user input. The algorithm was written with verilog using Quartus, implemented on an Altera DE2-115 board, and displayed using VGA.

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

## Design and Implementation
### Choosing a Picture
The first step in designing our image processor is choosing what type of image to test and process. Our primary constraint in choosing an image was memory. In order to execute the parallel processing necessary for kernel convolution we planned on storing the image in 9 different memories that could be simultaneously accessed. In order to have enough memory, we needed to make sure that the image we chose wouldn't occupy too much of the memory. We chose to convert a 900x900 jpg into a 200x200 8-bit color bitmap image. Whereas larger color picture formats typically use 3 separate values to represent the Red, Green, and Blue (RGB) intensities for each pixel, the 8-bit format condenses these 3 values into a singular 8-bit value (2-bits for blue, 3-bits each for green and red). This comes at the cost of resolution and image quality but the reduced image file size makes it far more manageable when storing to memory and processing. Having a high quality image is not essential to demonstrating image processing techniques, so this format meets the needs of our project nicely. We used Microsoft Paint to convert the original jpeg file (1) into 8-bit bitmap image file (2).

![](https://i.imgur.com/f3bS062m.jpg)(1)
![](https://i.imgur.com/GhSHN8B.jpg)(2)

We then used the following matlab script to convert the bitmap file into a .mif file that Quartus could read into its memory.
    
    //////////////////////////////////bitmap to .mif

    clear;  
    clc;  
    n=40000;%200*200  
    mat = imread('mountain.bmp');
    mat = double(mat);
    fid=fopen('mountain.mif','w');
    fprintf(fid,'WIDTH=8;\n');
    fprintf(fid,'DEPTH=40000;\n');
    fprintf(fid,'ADDRESS_RADIX=UNS;\n'); 
    fprintf(fid,'DATA_RADIX=HEX;');  
    fprintf(fid,'CONTENT BEGIN\n');
    for i=0:n-1  
        x = mod(i,200)+1;  
        y = fix(i/200)+1;  
        k = mat(y,x);
    fprintf(fid,'\t%d:%x;\n',i,k);  
    end  
    fprintf(fid,'END;\n');  
    fclose(fid);

### Memory

![](https://i.imgur.com/RmFw5wxl.png)
 
    ////////////////////////////////////Memory

    // addresses for all memories
        reg [15:0] addr;
         reg [15:0] addr1;
          reg [15:0] addr2;
           reg [15:0] addr3;
            reg [15:0] addr4;
             reg [15:0] addr5;
              reg [15:0] addr6;
               reg [15:0] addr7;
                reg [15:0] addr8;
				
    // output for all memories
        wire[7:0] q;
        wire[7:0] q1;
        wire[7:0] q2;
        wire[7:0] q3;
        wire[7:0] q4;
        wire[7:0] q5;
        wire[7:0] q6;
        wire[7:0] q7;
        wire[7:0] q8;
    
    // memory module for retrieving image data from ROM
        MEM myPic(addr,clk_25M,q);
        MEM1 myPic1(addr1,clk_25M,q1);
        MEM2 myPic2(addr2,clk_25M,q2);
        MEM3 myPic3(addr3,clk_25M,q3);
        MEM4 myPic4(addr4,clk_25M,q4);
        MEM5 myPic5(addr5,clk_25M,q5);
        MEM6 myPic6(addr6,clk_25M,q6);
        MEM7 myPic7(addr7,clk_25M,q7);
        MEM8 myPic8(addr8,clk_25M,q8);`

### VGA

    ///////////////////////////////////////////////////////////////////////////////VGA

   
    parameter    WIDTH  = 200;    		//image width
    parameter    HEIGHT  = 200;   		//image height

    output reg [7:0] data_r;		        //RGB outputs
    output reg [7:0] data_g;
    output reg [7:0] data_b;
    output reg hsync;				//horizontal synchronization signal
    output reg vsync;				//vertical synchronization signal
    output clk_25M;				//25MHz VGA clk

    reg [9:0] x_cnt;				//horizontal counter
    reg [9:0] y_cnt;				//vertical counter

    frequency_divider_by2 my_fdb2(clk,rst,clk_25M); // generate VGA_clock


    parameter H_SYNC_END   = 96;     //h-sync end time
    parameter V_SYNC_END   = 2;      //V- sync end time
    parameter H_SYNC_TOTAL = 800;    //h-total
    parameter V_SYNC_TOTAL = 524;    //v-total
	
																									
    always@(posedge clk_25M or negedge rst)	//horizontal scan
    begin  
       if(!rst) begin x_cnt <= 10'd0;end
       else if (x_cnt == H_SYNC_TOTAL) begin x_cnt <= 10'd0;end
       else begin x_cnt <= x_cnt + 1'b1;end
    end
   
    always@(posedge clk_25M or negedge rst)	//vertical scan
    begin    
       if(!rst) begin y_cnt <= 10'd0;end
       else if  (y_cnt == V_SYNC_TOTAL)begin y_cnt <= 10'd0;end
       else if (x_cnt == H_SYNC_TOTAL) begin y_cnt <= y_cnt + 1'b1;end
       else begin y_cnt <= y_cnt;end
    end
    
    always@(posedge clk_25M or negedge rst)  	//H_SYNC signal  
    begin
       if(!rst) begin hsync <= 1'd0;end
       else if (x_cnt == 10'd0)begin hsync <= 1'b0;end
       else if (x_cnt == H_SYNC_END)begin hsync <= 1'b1;end
       else  begin hsync <= hsync;end
    end
    
    always@(posedge clk_25M or negedge rst)	//V_SYNC signal
    begin    
       if(!rst) begin vsync <= 1'd0;end
       else if (y_cnt == 10'd0) begin vsync <= 1'b0;end
       else if (y_cnt == V_SYNC_END) begin vsync <= 1'b1;end
       else  begin vsync <= vsync;   end
    end 

### Inverting Filter
The filters were implemented using a finite state machine that applies the desired filter based on user input. 
If the input bits are set to the invert function then the following algorithm executes:

    if(S==invert) begin 	 //executes inversion algorithm when state=INVERT
			
        data_b[7:6]= 3-q[1:0];
	data_b[5:0]= 6'b111111;
	
	data_g[7:5]= 7-q[4:2];
	data_g[4:0]= 5'b11111;
			
        data_r[7:5]= 7-q[7:5];
	data_r[4:0]= 5'b11111;
	addr=(x_cnt-12)+(y_cnt+177)*10'd200;
			
    end 

Our filters piggyback off of the propagation of the x count and y count values from VGA, using these as indexes for the specific address of memory from which to retrieve image data. The invert filter is able to execute using only one memory because it is a very straight forward computation. each value simply subtracts the stored image value from the maximum possible value for that particular color. When this is applied to each RGB value it inverts the image.

### Kernel Convolution Implementation
The all of our other filters use kernel convolution to manipulate the image. Our code for implementing kernel convolution has two parts. The first part is a series of statements that assign RGB values to the pixel currently being accessed by the memory. Each value has two parts. The first is a conditional that checks for overflow. If the kernel computation exceeds the maximum possible value, then it is simply assigned the maximum value. Otherwise it is assigned the value calculated by kernel convolution. 

     else begin 						//executes kernel convolution algorithm during all other states
		
			if(((k[0]*q[1:0]+k[1]*q1[1:0]+k[2]*q2[1:0]+k[3]*q3[1:0]+k[4]*q4[1:0]+k[5]*q5[1:0]+k[6]*q6[1:0]+k[7]*q7[1:0]+k[8]*q8[1:0])/divide)>3)	begin 
				data_b[7:6] = 2'd3;
				data_b[5:0]= 6'b111111;
				end 
		
			else begin 
				data_b[7:6]= ((k[0]*q[1:0]+k[1]*q1[1:0]+k[2]*q2[1:0]+k[3]*q3[1:0]+k[4]*q4[1:0]+k[5]*q5[1:0]+k[6]*q6[1:0]+k[7]*q7[1:0]+k[8]*q8[1:0])/divide);
				data_b[5:0]= 6'b111111;
				end 
	
			if((k[0]*q[4:2]+k[1]*q1[4:2]+k[2]*q2[4:2]+k[3]*q3[4:2]+k[4]*q4[4:2]+k[5]*q5[4:2]+k[6]*q6[4:2]+k[7]*q7[4:2]+k[8]*q8[4:2])/divide>7)	begin
				data_g[7:5]= 3'd7;
				data_g[4:0]= 5'b11111;
				end
			
			else begin
				data_g[7:5]= (k[0]*q[4:2]+k[1]*q1[4:2]+k[2]*q2[4:2]+k[3]*q3[4:2]+k[4]*q4[4:2]+k[5]*q5[4:2]+k[6]*q6[4:2]+k[7]*q7[4:2]+k[8]*q8[4:2])/divide;
				data_g[4:0]= 5'b11111;
				end
	
			if((k[0]*q[7:5]+k[1]*q1[7:5]+k[2]*q2[7:5]+k[3]*q3[7:5]+k[4]*q4[7:5]+k[5]*q5[7:5]+k[6]*q6[7:5]+k[7]*q7[7:5]+k[8]*q8[7:5])/divide>7)	begin
				data_r[7:5]= 3'd7;
				data_r[4:0]= 5'b11111;
				end
				
			else begin
				data_r[7:5]= (k[0]*q[7:5]+k[1]*q1[7:5]+k[2]*q2[7:5]+k[3]*q3[7:5]+k[4]*q4[7:5]+k[5]*q5[7:5]+k[6]*q6[7:5]+k[7]*q7[7:5]+k[8]*q8[7:5])/divide;
				data_r[4:0]= 5'b11111;
				end
The kernel values are represented by the individual indices of a 9-bit long, 3-bit wide array used to temporarily store each 3-bit kernel value. This allows the kernel values to be interchanged based on user input.  

The second part is responsible for retrieving the 3x3 image values surrounding the target pixel. It does so by determining the image address based on the propogation of x count and y count VGA values. This is where all nine memories are taken advantage of in order to access and multiply all nine indices of the kernel simultaneously.   

			addr=(x_cnt-12)+(y_cnt+177)*10'd200-WIDTH-1;		//retrieves values at each kernel address from memory
			addr1=(x_cnt-12)+(y_cnt+177)*10'd200-WIDTH;
			addr2=(x_cnt-12)+(y_cnt+177)*10'd200-WIDTH+1;
			addr3=(x_cnt-12)+(y_cnt+177)*10'd200-1;
			addr4=(x_cnt-12)+(y_cnt+177)*10'd200;
			addr5=(x_cnt-12)+(y_cnt+177)*10'd200+1;
			addr6=(x_cnt-12)+(y_cnt+177)*10'd200+WIDTH-1;
			addr7=(x_cnt-12)+(y_cnt+177)*10'd200+WIDTH;
			addr8=(x_cnt-12)+(y_cnt+177)*10'd200+WIDTH+1;
	
		end 

## Results
When complete, our algorithm effectively stores and processes the image with the following filters:
### Identity
![](https://i.imgur.com/bhlHdb1.jpg)
### Brighten
![](https://i.imgur.com/h4TggeA.jpg)
### Gaussian Blur
![](https://i.imgur.com/CM3s4zZ.jpg)
### Invert
![](https://i.imgur.com/xfXMATc.jpg)

Additionally we successfully implemented a custom kernel function which can be seen in our demo video (click on image):

[![IMAGE ALT TEXT](https://i.imgur.com/QeWpsKZ.jpg)](https://youtu.be/2ujU9qDhLFA "ECE287 Final Project- Image Processor")






    
