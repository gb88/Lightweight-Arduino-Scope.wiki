An example of graphical interface has been written in Python, using the folliwing library:

* os
* wx
* serial
* matplotlib
* numpy
* pylab

The interface implement the following functions:

* Time settings
* Amplitude settings
* Trigger level
* Trigger edge selection
* Working mode: free run,  trigger, one shot
* Trigger delay
* Pause/Resume
* Export in csv format
* Export image (.png) of the current plot

The easiest way to run it on Windows is to install [Python (x,y)](https://code.google.com/p/pythonxy/) and [pySerial](http://pyserial.sourceforge.net/index.html# ).

![interface](https://github.com/gb88/Lightweight-Arduino-Scope/blob/master/img/interface.png)

**Sampling frequency of the differnet time selection**
___

_**Arduino Uno:**_

13us: 76.9kHz

39us:   76.9kHz

65us:   76.9kHz

130us:  76.9kHz

325us:  76.9kHz

650us:  76.9kHz

1.04ms: 76.9kHz

1.43ms: 76.9kHz

1.95ms: 76.9kHz

2.6ms:  76.9kHz

3.9ms:  38.4kHz

4.16ms: 19.2kHz

5.2ms:  38.4kHz

5.72ms: 19.2kHz

7.8ms:  19.2kHz

10.4ms: 19.2kHz

15.6ms: 9.6kHz

20.8ms: 9.6kHz

_**Arduino Mega:**_

13us: 76.9kHz

39us:   76.9kHz

65us:   76.9kHz

130us:  76.9kHz

325us:  76.9kHz

650us:  76.9kHz

1.04ms: 76.9kHz

1.43ms: 76.9kHz

1.95ms: 76.9kHz

2.6ms:  76.9kHz

3.9ms:  76.9kHz

4.16ms: 76.9kHz

5.2ms:  76.9kHz

5.72ms: 76.9kHz

7.8ms:  76.9kHz

10.4ms: 76.9kHz

15.6ms: 38.4kHz

20.8ms: 38.4kHz

31.2ms: 19.2kHz

41.6ms: 19.2kHz

52ms:   9.6kHz

62.4ms: 9.6kHz

72.8ms: 9.6kHz

83.2ms: 9.6kHz

