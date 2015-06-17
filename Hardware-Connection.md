The Lightweight Arduino Scope is a plug and play solution for the acquisition of a signal with Arduino so only two pin must be connected:
* _**AVREF:**_ connect to 5V o 3.3V or custom voltage value, gives the voltage reference to the ADC of Arduino
* **_A1:_** connect to the analog signal to acquire, by default this pin is used for the acquisition (remember that can accept 0 - AVREF)

___
### Custom analog front end can be connected on the A1 pin enabling the acquisition of different analog signal (positive and negative value ecc) and to increase the impendance of the analog input.
___
**Reference of the Analog signal:**

The signal to acquire must have the same reference of the Arduino board, but almost always is not possible to put together the GND of different circuit (BE CAREFULL TO AVOID SHORT CIRCUIT). The best solution is to build an analog front end.

###Analog Front End Example###
___
[Here](https://github.com/gb88/Lightweight-Arduino-Scope/tree/master/Ligthweight_Arduino_Scope_Front_End) you can find the KiCad project of an example of analog front end based on Op Amp that can accept signal in range 0-5V. In the graphical interface puth k = 2 at line 19 in the .py file.

![front_end_example](https://github.com/gb88/Lightweight-Arduino-Scope/blob/master/img/front_end.png)
 