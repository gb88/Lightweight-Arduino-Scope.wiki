###  Acquisition Command 
___________
The command is composed of 5 bytes:

`0xAA | trigger_mode & sampling frequency | trigger level | trigger delay high | trigger delay low`

where:

**0xAA:** is the hex code used to start the acquisition of the signal

**trigger mode & sampling frequency:** is the logical OR of the trigger mode and the sampling frequency selections.

The following values of sampling frequency are availables:

76.9kHz: 0x01

38.4kHz: 0x02

19.2kHz: 0x03

9.6kHz : 0x04

for the trigger the possibilities are:

0x00: trigger off, free running mode

0x90: trigger on on the rising edge

0xA0: trigger on on the falling edge
