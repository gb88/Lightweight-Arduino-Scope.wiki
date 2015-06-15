The firmware is writtend in C and heavily use the interrupt to manage the UART and the ADC.

To run the code on Arduino just compile and load it.

To change the baud rate just edit the following define:

_\#define BAUDRATE 1000000_

To change the default acquisition channel change the number in the CH define:  

_\#define CH 	0x01_ 

possibilities:

Arduino Uno and Mega:

A0: 0x00

A1: 0x01

A2: 0x02

A3: 0x03

A4: 0x04

A5: 0x05

Mega Only:

A6: 0x06 

A7: 0x07

A8: 0x08

A9: 0x09

A10: 0x0A

A11: 0x0B

A12: 0x0C

A13: 0x0D

A14: 0x0E

A15: 0x0F