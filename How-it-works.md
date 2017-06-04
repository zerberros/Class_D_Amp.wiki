This project has been subdivided into four parts:

### Triangular signal:

To generate a triangular signal, an integrated circuit TLC555 has been used in astable mode, the output of which is inverted by the BJT Q_1 and Q_8.

The inverted signal serves to alternately polarize the BJTs Q2 and Q3 which works as a current source. Via the resistors R3 and R4 and the 2 zener diodes, the desired gate voltage value is obtained for the polarization, in this case 3.6V.

The resistors R5 and R6 regulate the current source which is responsible for charging and discharging the capacitor C2 and producing the triangular signal. When the capacitor voltage reaches 1/3 and 2/3 of Vcc, the TLC555, fed back by pin 6 and 2, inverts its output.

### PWM signal

### Dead times

### Drivers, MOSFETs, and filan filer
