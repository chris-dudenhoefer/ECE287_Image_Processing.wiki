### Memory
We used nine different on-board ROM to store one particular picture nine different times. Then we pull out color values of eight pixels which surround center by using different address instruction to the rest of eight different memories.
using wire as output of memories.
* 8-bit memory depth because the picture are 8-bit.
* 41000 memory size determined by picture size (200x200).

![](https://i.imgur.com/RmFw5wxl.png)

9 address registers are assigned values during convolution process (incremented by x_count and y_count values)
To retrieve data from memory, address is inputted and corresponding data is assigned to 8-bit q value.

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
        MEM  myPic(addr,clk_25M,q);
        MEM1 myPic1(addr1,clk_25M,q1);
        MEM2 myPic2(addr2,clk_25M,q2);
        MEM3 myPic3(addr3,clk_25M,q3);
        MEM4 myPic4(addr4,clk_25M,q4);
        MEM5 myPic5(addr5,clk_25M,q5);
        MEM6 myPic6(addr6,clk_25M,q6);
        MEM7 myPic7(addr7,clk_25M,q7);
        MEM8 myPic8(addr8,clk_25M,q8);`

### VGA
The code for our VGA signal generator is based largely on source code found online with minor adjustments made to accommodate for the resolution and size of our image. 

The 640x480 resolution of the screen necessitates a 25MHz clock, so a module that produces a clock at half the frequency of the 50 MHz on board clock is instantiated within this block of code.

The algorithm outputs x_count and y_count signals that are used to determine image positioning whenever the image is displayed elsewhere in the program.

The horizontal and vertical sync outputs are necessary inputs for the computer monitor to track image position when displaying images.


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