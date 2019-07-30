_Path to it is selfLib/pmmMain/pmmImu_

A simple class that connects the main code with HMC5883L, BMP085 and MPU6050 sensors libraries. They were modified by me to fix some stuff, add functionalities (request timeout, other ports, etc) or change some specific stuff. I would say that I changed 35% each one.


### Here are the links to the original repositories:

BMP085:   https://github.com/JeffyW/Adafruit_BMP085_Unified/tree/Optimized

HMC5883L: https://github.com/jarzebski/Arduino-HMC5883L 

MPU6050:  https://github.com/jarzebski/Arduino-MPU6050

(I think Jarzębski passed away. He is inactive for ~2 years at GitHub and at his blog, and didn't answered my Pull Request.)


***


There are ~20 functions on the IMU class. Here, only the main ones are listed:

* ### init()
Initializes all the inertial sensors using the specified port [1].

* ### update()
Updates all the sensors. As the barometer is a little slow (~20ms between each measure on the best resolution), there is a special return that tell us that the barometer has updated, the BarGotPressure enum. Check the rocketAvionic Routine code to see how to use it.

* ### setDeclination(float degrees) or setDeclination(latitude, longitude)
Sets the magnetic declination (https://www.meccanismocomplesso.org/arduino-magnetic-magnetic-magnetometer-hmc5883l). There are some ways to call this function. You can simply put in the argument the angle degree in float (negative for west, positive for east), or you can even call this function with the current location, with the float or int32_t notation (NeoGPS lib can output lat and lon in int32_t), where I made a code which translates the location to declination. (read the .txt in magneticDeclinationByCoord directory)

You can also get the magnetic declination in websites like this one http://www.magnetic-declination.com . The value already have the + or - signal.

**Read this:** The initMagnetometer(), which is called by init(), will call this function automatically, using the degree macro PMM_MAGNETIC_DECLINATION_DEGREE, defined at pmmConsts.h . So, you don't need to call this function! Just change the macro value!

* ### There are multiple easy ways to retrieve the sensors data.
Read the imu.h file and chose yours. Also read the default Routines to see them being used.

***

[1] Will use the I2C port defined in pmmConsts.h, at the macro "PMM_IMU_I2C_CHANNEL". Be sure to change it to the desired port (Wire, Wire1, Wire2, etc).