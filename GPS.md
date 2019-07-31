A simple class that connects the main code with the NeoGPS library (https://github.com/SlashDevin/NeoGPS).

The main functions are:
* ### init()
Initializes the GPS at the specified port [1].

* ### update()
If there is a new GPS fix, will update the stored values.

* ### distanceToInMeters(int32_t targetLatitude, int32_t targetLongitude)
Returns in double, the distance between the current position and the target position.

* ### bearingToInDegrees(int32_t targetLatitude, int32_t targetLongitude)
Returns in float, the bearing in degrees between the current position and the target position. 360-0 is North, 90 East, 180 South, 270 West. Yes, will return any angle between them.

[1] Will use the Serial port defined in pmmConsts.h, at the macro "PMM_GPS_PORT". Be sure to change it to the desired port (Serial, Serial1, Serial2, etc).