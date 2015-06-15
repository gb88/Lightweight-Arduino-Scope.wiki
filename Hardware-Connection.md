The Lightweight Arduino Scope is a plug and play solution only two pin must be connected:
* _**AVREF:**_ connect to 5V o 3.3V or custom voltage value, gives the voltage reference to the ADC of Arduino
* **_A1:_** connect to the analog signal to acquire, by default this pin is used for the acquisition (remember that can accept 0 - 5V)

**Reference of the Analog signal:**

The signal to acquire must have the same reference of the Arduino board, but not always you can put together the GND so BE CAREFULL TO AVOID SHORT CIRCUIT. The best solution is to build an analog front end based on Op Amp also to overcome the limitation of 0-5V at the input of A1. 