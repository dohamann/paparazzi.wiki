# Search mathematical model

# Simulation
## Set up v-rep
[Download](http://www.coppeliarobotics.com/downloads.html) the v-rep archive and unzip it.  
[Download](https://github.com/dohamann/paparazzi/blob/master/sim/utilitiesFun.lua) **utilitiesFun.lua** in the newly created directory. This will make the script file globally accessible from all scenes.  
[Download](https://github.com/dohamann/paparazzi/blob/master/sim/SingleWall.ttt) **singleWall.ttt** - this is the scene setting used for simulation purposes.

Open v-rep either by running the .exe (Windows) or by calling ./vrep.sh (in case you are using Linux).  
Go to File > Open scene... and load singleWall.ttt

**Note**: v-rep runs significantly better on UNIX.

## Using the scene

From "Scene hierarchy" open the script associated with the dummy object (a small document icon on its right side).  
There we can find two types of code:  
1) code related strictly to the practical assignment (that should later be implemented in the existing system).  
2) code used only for simulation purposes: it is surrounded by > SIMULATION ONLY warnings and bears importance only to the purposes of achieving a better simulation (e.g control over sensor update rates or alternative flight modes in order to test only certain components of the system).  
This type of code must not be implemented.  
There are additional comments included in the code in order to make the porting task easier.

## Interpreting the code  

### Global variables / constants

_MAX_PROXY_DIST and _MAX_IR_DIST - use to define the maximal measurable distance from sonar and IR sensors.  
_TOLERABLE_PROXY_DIST - if the finken approaches any obstacle closer than this distance, a collision avoidance procedure will be activated.  
_FLIGHT_HEIGHT - the desired height which the quadcopter will attempt to maintain.  
_MIN_HEIGHT - the minimal altitude during the take-off. Once it is achieved, all remaining strategies (including collision avoidance and sonar data) may be activated.  
_TIME_FROM_START, _UPDATE_RATE_COEFF, tickCounter - variables used to simulate lower frequency. Currently v-rep has a problem with frequencies different from the default one (50ms update interval). In order to simulate correctly the behavior of the system under lower update rates, a simple counter can be utilized: always increment by 1 and apply the modulo division with base _UPDATE_RATE_COEFF. If the result is 0, execute the program logic (sensing or actuation), otherwise continue to next iteration.  
proxyDist, oldProxyDist - state variables. Arrays used to store sonar readings.  
irDist, oldIRDist - state variables. Used to store IR sensor readings.  
controllerMode - defines what collision avoidance strategy should be simulated (one scene can be easily reused to simulate different scenarios). Set to _CModeLinear (very basic solution) or  _CModeDirectPID (corresponds to the practical solution of this project).  
proxyHandles and irHandle - store handles for the respective sensors.  

### Actuation

1. Check the current state of the counter. According to frequency adjustment, may skip the following steps.  
2. Measure difference between current height and the target one. Feed error and adjusted time step to the vertical PID controller.  
3. Set throttle to the result from the vertical PID controller.  
4. Check every sonar sensor.  
4.1 If measured distance is under the tolerable, use the corresponding PID controller to adjust the angle (positive/negative for pitch over x-axis, positive/negative for roll over y-axis.  
4.2 If measured distance is within limit, reset the state of PID controller (collision has been avoided, end of process).  
5. Apply step 4. similarly to IR sensor.  

### Sensing

1. Check the current state of the counter. According to frequency adjustment, may skip the following steps.  
2. Evaluate trigonometric functions of the roll and pitch.  
3. For every sonar sensor get current reading and adjust the value via cosX or cosY.  
4. Similar for IR distance, use tanX and tanY.  

### Utilities

newPIDController(p, i, d, errorScaleCoeff, pidScaleCoeff) - constructor for PID controller. In order to avoid float arithmetic (which can be dangerously slow), two scaling coefficients are added: pidScaleCoeff is with regard to the p, i and d coefficients (e.g 0.6, 0.8, 0.4, which should be multiplied by 10 to convert to integers). In order to avoid rounding errors, errorScaleCoeff is used.  
pS, iS, dS - scaled p, i and d coefficients.  
setMinMax() - set mix and max to scaled boundaries. Also sets the integral to 0.  
adjust() - evaluate a correction output based on a scaled up error and coefficients. The result is scaled down to avoid inconsistency.  
getUpdateRateCoeff() - centralized source of configuration. Returns how many times the default update rate has to be slowed down.  
getAsInt() - returns an int from any float.  
getScaleCoeff() - centralized source of configuration. Returns what scaling should be applicable.  
getScalePIDCoeff() - similar, regards only the p, i and d coefficients.  
getAsIntScaled() - multiply the (float) feed by a scale. Then convert result to integer.  
getRealValue() - the reverse operation: turn an integer value back to float, according to the scaling coefficients.   

# Analysis of the sonar

For the following tests this sonar sensor was used
* 4x Maxbotix I2CXL-MaxSonar-EZ0 (([Datasheet](http://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf)))

   * I2C addresses: 0x71, 0x72, 0x73, 0x74

## Static deviation

In best case scenarios, the sensors would always measure about 3 cm less then expected. E.g. real distance 50 cm, measured distance 27 cm. This could vary for about 1 cm.

## Measurement angle

In all measured distances, the sonar was able to identify obstacles as far as 20 cm (?) to the left and right of the sensor.

It seems, as if sonar waves only return after hitting an obstacle at 90°, which was possible with angles at about 40°.

## Influence by rotor

On the following linked pages the readings for the ultrasonic sensors can be found.
The goal of these tests is to know, in how far the rotors have influence on the ultrasonic sensors.
The modul "FINKEN_ACTUATORS_MODEL" shows the thrust and the modul "FINKEN_SENSOR_MODEL" shows the "distance_d_front", the measurement of the front ultrasonic sensor.


Here the Quadrocopter was hand held in the air and kept in the specified distance and 
the engine was slowly brought to maximum power. (E.g. air 30 cm)

<a href="https://github.com/dohamann/paparazzi/wiki/Air-30-cm">Air 30 cm</a>

<a href="https://github.com/dohamann/paparazzi/wiki/Air-80-cm">Air 80 cm</a>

<a href="https://github.com/dohamann/paparazzi/wiki/Air-100-cm"> Air 100 cm</a>

For the test on the table of the Quadrocopter was placed on a table and kept in the specified distance and 
the engine was slowly brought to maximum power.

<a href="https://github.com/dohamann/paparazzi/wiki/Table-30-cm"> Table 30 cm</a>

<a href="https://github.com/dohamann/paparazzi/wiki/Table-50-cm">Table 50 cm</a>

Result:
The motor has hardly any influence on the sensor.