A simple class that connects the main code with the NeoGPS library (https://github.com/SlashDevin/NeoGPS).

The main functions are:
* ### init()
Initializes the GPS at the specified port [1].

* ### update()
If there is a new GPS fix, will update the stored values.

[1] Will use the Serial port defined in pmmConsts.h, at the macro "PMM_GPS_PORT". Be sure to change it to the desired port (Serial, Serial1, Serial2, etc).