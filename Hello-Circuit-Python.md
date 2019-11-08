# Hello CircuitPython (and Metro and Mu)
## Objective
The Objective of this assignment was to introduce us to our new tools. we learned 
## Pictures


## Lessons Learned


### PWM


### Analog Out
I also learned that the Metro M0 Express can do true analog, thanks to a DAC (digital to analog converter) on pin A0. You can use analogio to write a value between 0 and 65535 (216-1) and that will correspond to a voltage between 0 and 3.3 V. The DAC on the SAMD21 is a 10-bit output, from 0-3.3V, so that should get me a resolution of 0.0032 Volts. Nice. But, I didn't use that though. I used PWM.
