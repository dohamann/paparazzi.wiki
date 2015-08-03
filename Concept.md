# PID controller

A proportional-integral-derivative controller (PID controller) is a control loop feedback mechanism (controller) widely used in industrial control systems. A PID controller calculates an error value as the difference between a measured process variable and a desired setpoint. The controller attempts to minimize the error by adjusting the process through use of a manipulated variable.

The PID controller algorithm involves three separate constant parameters, and is accordingly sometimes called three-term control: the proportional, the integral and derivative values, denoted P, I, and D. Simply put, these values can be interpreted in terms of time: P depends on the present error, I on the accumulation of past errors, and D is a prediction of future errors, based on current rate of change. The weighted sum of these three actions is used to adjust the process via a control element such as the position of a control valve, a damper, or the power supplied to a heating element. <sup>[1](https://en.wikipedia.org/wiki/PID_controller)</sup>

## Implementation - generally
* P - present error:

   * This is the current measurement from the sensor.
* I - past error:

   * with the help of a ring buffer the past 6 values are getting saved and will be updated with each measurement.
* D - prediction of future errors:

   * With the help of the past errors, form the I part, and an counter that counts the time the future error will be predicted.

Connecting all parts:
Generally to get the result of controller the P, I and D parts added together in equation like a * P + b * I + c * D = result. Where a, b and c constants are used for weighting every error. These constants are determined by testing to see how they work the best together.

# PID controller for collision avoidance
For each direction (front, right, back, left), there is an ultrasonic sensor on copter. For each sensor the PID controller will be calculated separately.
If an object in 100 cm distance is detected the quadrocopter starts to move away from the object. This happens with the help of change of the setpoints from the angles alpha and beta. These two angles describe how the quadrocopter is in the air regarding the X- and Y-axis. This axis are seen horizontal to the ground.

# Height regulator
In order to measure the height an infrared sensor is used. This axis vertical to the ground is the Z-axis.
Our goal is to maintain a hight of 50 cm, which is set in the flight plan.
In order to do so the error between the setpoint and the measured vale is calculated.
If there is no error everything is fine. But if there is an error the thrust will be calculated new. This happens with the help of the last two thrust values and the last 2 error values. This formula idea is [??? Christoph fragen???]

#Modules
There are the modules:
- finken_model_sensors, which sets the values for the sensors and doing also some filtering. It has a frequency of 3.75 Hz, because the i2c bus works with 15 Hz and there are 4 Sensor connected to it.
- wall_avoidance_controller, which contains the wall avoidance and it has a frequency of 3.75 Hz, because this module uses the values from finke_model_sonsors.
- finken_model_system, which contains the height control and also telemetry. It has a frequency of 30 Hz.
- float_controller, which contains the acceleration calculation. It is implemented, but not used (see future work).