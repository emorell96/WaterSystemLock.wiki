# RTD Measurement Board:

This board allows the measurement of temperatures from Pt100 probes. It can easily be modified to accommodate other kinds of resistive probes by changing the reference resistance for the 0 V point. Having said this, this hasn't been tested and the board is provided publicly as is so it would be up to the user to change the giving resistances.

By default, with the current resistor values for R4 and R5, the board will output (analog outputs from the INA826 which are buffered with an OP Amp) an analog value from 0 V to 5 V where 0 V represents 15 degrees Celsius, and 5V represents 45 degrees Celsius. This can be changed by adjusting the gain (resistor R3) and the initial 0V point (resistor bridge R4, R5).