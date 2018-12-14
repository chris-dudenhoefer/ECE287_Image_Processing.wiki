## Inverting Filter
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

Our filters piggyback off of the propagation of the x count and y count values from VGA, using these as indices for the specific address of memory from which to retrieve image data. The invert filter is able to execute using only one memory because it is a very straight forward computation that does not require parallel computing. Each value simply subtracts the stored image value from the maximum possible value for that particular color. When this is applied to each RGB value it inverts the image.

## Kernel Convolution Implementation
All of our other filters use kernel convolution to manipulate the image. Our code for implementing kernel convolution has two parts. The first part is a series of statements that assign RGB values to the pixel currently being accessed by the memory. Each value has two parts. The first is a conditional that checks for overflow. If the kernel computation exceeds the maximum possible value, then it is simply assigned the maximum value. Otherwise it is assigned the value calculated by kernel convolution. 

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
The kernel values are represented in this formula by the individual indices of a 9-bit long, 3-bit wide array used to temporarily store each 3-bit kernel value. This allows the kernel values to be interchanged based on filter selection or user input.  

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
