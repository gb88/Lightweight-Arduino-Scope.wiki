### Serial Settings
___
The default settings for the serial port are:
* _**baud rate**_: 1000000
* _**parity**_: None
* _**stop bit**_: 1


##  Acquisition Command 
___________
The command is composed of 5 bytes:

_| 0xAA |_

_| trigger_mode & sampling frequency |_

_| trigger level |_

_| trigger delay H |_

_| trigger delay L |_

where:

**0xAA:** is the HEX code used to start the acquisition of the signal

**trigger mode & sampling frequency:** is the _bitwise OR_ of the trigger mode and the sampling frequency selections.

sampling frequency availables:

* 76.9kHz: 0x01

* 38.4kHz: 0x02

* 19.2kHz: 0x03

* 9.6kHz : 0x04

trigger possibilities:

* trigger off, free running mode: 0x00

* trigger on with rising edge:  0x90

* trigger on with falling edge: 0xA0

**trigger level:** 0 - 0xFF corresponding to 0 - AVREF Volt

**trigger delay H:** high byte of the integer value representing the number of samples that are saved before the trigger event

**trigger delay L:** low byte of the integer value representing the number of samples that are saved before the trigger event

The trigger delay can range from 0 to 2000 for Arduino Uno and from 0 to 8000 for Arduino Mega.

**_Expected answer:_**

The standard answer at the Acquisition Command is the ACK byte:

_| 0xCC |_

After some time (dependent on the sampling frequency and on the trigger settings) another ACK byte is sent 
when the acquisition is complete. 

## Get Data Command
___________
The command is composed of 1 bytes:

_| 0xEE |_

and allows to read the acquired data.

**_Expected answer:_**

Arduino Uno: 2000 bytes

Arduino Mega: 8000 bytes 

Each byte represent an 8 bit acquired samples.

## Command Example
____
**Free running mode at 76.9kHz**

_| 0xAA |_ 

_| 0x01 |_
 
_| 0x00 |_                    

_| 0x00 |_

_| 0x00 |_

Answer:

 _| 0xCC |_ ---> ..some ms.. ---> _| 0xCC |_ 

Get Data:

_| 0xEE |_

Answer:

_| samples 1 |_ 

_| samples 2 |_

...

...

_| samples 2000/8000 |_

___
**Trigger on with rising edge and half level with sampling frequency 38.4kHz and 0 samples delay**

_| 0xAA |_ 

_| 0x91 |_
 
_| 0x7F |_                    

_| 0x00 |_

_| 0x00 |_

Answer:

 _| 0xCC |_ ---> ..some ms.. ---> _| 0xCC |_ 

Get Data:

_| 0xEE |_

Answer:

_| samples 1 |_ 

_| samples 2 |_

...

...

_| samples 2000/8000 |_

___
**Trigger on with falling edge at half level with sampling frequency 9.6kHz and 500 samples delay**

_| 0xAA |_ 

_| 0x94 |_
 
_| 0x7F |_                    

_| 0x01 |_

_| 0xF4 |_

Answer:

 _| 0xCC |_ ---> ..some ms.. ---> _| 0xCC |_ 

Get Data:

_| 0xEE |_

Answer:

_| samples 1 |_ 

_| samples 2 |_

...

...

_| samples 2000/8000 |_