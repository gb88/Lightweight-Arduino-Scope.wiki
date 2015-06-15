The firmware is writtend in C and heavily use the interrupt to manage the UART and the ADC.

To run the code on Arduino just compile and load it.

To change the baud rate just edit the following define:

_\#define BAUDRATE 1000000_

To change the deault aquisition channel change the number in the CH define:  

_\#define CH 	0x01_ 

possibilities:

A0: 0x00

A1: 0x01

A2: 0x02

A3: 0x03

A4: 0x05

A6: 0x06

A7: 0x07