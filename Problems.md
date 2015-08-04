# Environment
The draft, produced by the rotors of the quadrocopter, blows the construction foil of our arena backwards, but not the safety net. However the measured distance is the one of the construction foil. So the quadrocopter flies into the net. Right now it is solved that is trying to maintain a distance of 70 cm from the wall. This way a 
collision with the net can be delayed, but not completely prevented. In the future maybe the building foil will be changed to bathroom curtains.

Update:
The construction foil was changed to bathroom curtains. However the distance of 70 cm to the wall will still be kept in order to avoid the wall.

#Take off
Correct infrared measurements are only to be expected over a height of 20 cm. Additionally, because of the input angle of the sonars, it is possible for them to detect the ground while standing on the floor.  Hence, height control and wall avoidance can only work reliable at a certain height. That means, that starting the copter needs a separate routine. 

This is done by using a fixed throttle for 4s, while avoiding walls manually. 

##Windup

If the height controller runs during take off and is not able to decrease his error (since his output is ignored), it is possible, that the integral part grows too large. At the point of switching to the autonomous navigation, the high integral part causes the copter to jump to ceiling.

It is possible to reset the controller before switching to autonomous navigation. This could cause the problem of a high derivative part. If the thrust jumpes from zero to any higher value, the controller believes in a fast rise. It will lower its thrust, which causes the copter to crash into the ground. Therefore, only the integral part should be resetted, not the derivative part.

# Sonar
## Analysis of the sonar
For the following tests this sonar sensor were used
* 4x Maxbotix I2CXL-MaxSonar-EZ0 (see [Datasheet](http://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf))

   * I2C addresses: 0x71, 0x72, 0x73, 0x74

### Static deviation

In best case scenarios, the sensors would always measure about 3 cm less then expected. E.g. real distance 50 cm, measured distance 47 cm. This could vary for about 1 cm.

### Measurement angle

In all measured distances, the sonar was able to identify obstacles as far as 25 cm to the left and right of the sensor.

It seems, as if sonar waves only return after hitting an obstacle at 90°, which was possible with angles at about 40°.

### Influence by rotor

On the following linked pages the readings for the ultrasonic sensors can be found.
The goal of these tests is to know, in how far the rotors have influence on the ultrasonic sensors.
The modul "FINKEN_ACTUATORS_MODEL" shows the thrust and the modul "FINKEN_SENSOR_MODEL" shows the "distance_d_front", the measurement of the front ultrasonic sensor.


Here the quadrocopter was hand held in the air and kept in the specified distance and 
the engine was slowly brought to maximum power. (E.g. air 30 cm)

[Air 30 cm](Air-30-cm)

[Air 80 cm](Air-80-cm)

[Air 80 cm](Air-100-cm)

For the test on the table of the quadrocopter was placed on a table and kept in the specified distance and 
the engine was slowly brought to maximum power.

[Table 30](Table-30-cm)

[Table 50](Table-50-cm)

Result:
The motor has hardly any influence on the sensor.

##Frequency
In order to get more measurements from the ultrasonic sensors the frequency was raised up to 12 hertz for all 4 sensors. That is, we got a measurement for each sensor with 3 hertz.

In order to raise the measurement frequency it has also tried to get the measurement from two opposing sensors simultaneously. It turned out, that those sensors still influences each other, which causes wrong measurement. Therefor, this approach was rejected.

##Freeze
Sometimes the sonar stopped the measurement and gave back a fixed value. This was repaired by Christoph Steup through fixing the driver.
Also the telemetry stopped working from time to time, but this was also fixed by Christoph Steup. 

##Default value
The ultrasonic sensor can measure up to 765 cm. If no object is detected, the maximum value (765) will be returned. This is a problem, because it can end up in spikes in the measurement. Without any filter, this could result in unstable flight behaviour. Therefore the value 765 will be ignored and the value from the previous measurement will be taken.