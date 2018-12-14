State machine is primarily governed by the following case statement:

    case(filter)
	ID:  	NS=identity;
	INV:  	NS=invert;
	BL:   	NS=blur;
        BR:   	NS=brighten;
        CUST: 	NS=custom;
    endcase

Custom case triggers additional states for the sequential assignment of custom kernel values.
All other states simply assign their respective kernel or algorithm (invert).

![](https://i.imgur.com/cM1biva.jpg)