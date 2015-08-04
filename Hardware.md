![](https://github.com/dohamann/paparazzi/blob/master/image/lowHardware.jpg)
#Sensors
+ **1 &rarr;** 4x Ultrasonic sensores for each direction
 + Type of the sensor: Maxbotix I2CXL-MaxSonar-EZ0 (see [Datasheet](http://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf)) 
 + I2C addresses: 0x71, 0x72, 0x73, 0x74
 + Range: 25-765cm, objects closer than 25 cm range as 25 cm.
 + Regarding to our tests, the accuracy of the sensors are 2 ± 1 cm.
 
+ **4 &rarr;** 1x Analogue IR Distance Measurement
 + Type pf the sensor: GP2Y0A02YK0F (see [Datasheet](https://www.sparkfun.com/datasheets/Sensors/Infrared/gp2y0a02yk_e.pdf))
 + Measuring distance: 20 to 150 cm

#Motors
+ **2 &rarr;** Brushless electric motor for multi-rotor aircraft 
 +  Type: T-Motor MT1306 3100KV 2.0 

+ **3 &rarr;** Brushless Sensorless Motor Speed Controller 
 + Type: BL-Heli Speedcontroller: XP-7A (see [Datasheet] (http://www.nanoheli.net/nanoheli/uploads/tx_cdtdownloads/7A-ESC-V2_2-27-09-2009.pdf)) 

