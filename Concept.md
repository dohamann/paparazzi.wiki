# PID controller

A proportional-integral-derivative controller (PID controller) is a control loop feedback mechanism (controller) widely used in industrial control systems. A PID controller calculates an error value as the difference between a measured process variable and a desired setpoint. The controller attempts to minimize the error by adjusting the process through use of a manipulated variable.

The PID controller algorithm involves three separate constant parameters, and is accordingly sometimes called three-term control: the proportional, the integral and derivative values, denoted P, I, and D. Simply put, these values can be interpreted in terms of time: P depends on the present error, I on the accumulation of past errors, and D is a prediction of future errors, based on current rate of change. The weighted sum of these three actions is used to adjust the process via a control element such as the position of a control valve, a damper, or the power supplied to a heating element. <sup>[1](https://en.wikipedia.org/wiki/PID_controller)</sup>

## Implementation

Each of the four sonars of the copter is connected with one pid controller. The _error_ is therefore defined by the difference between the sensors current measurment and the desired target distance to walls.

The past errors are contained within a ring buffer of six elements. The _integral_ value is calculated by the addition of these errors, multiplied with the duration of one time step.

The _derivative_ value is calculated from the change of the last to the current error, divided by the duration of one time step.

The pid result is then defined by _error_ * P + _integral_ * I + _derivative_ * D.

P = 2.5

I = 0

D = 0.2

## Implementation - generally
* P - present error:

   * This is the difference between the current measurement from the sensor and the desired target value.
* I - past error:

   * With the help of a ring buffer the past 6 values are getting saved and will be updated with each measurement.
* D - prediction of future errors:

   * With the help of the past errors, form the I part, and an counter that counts the time the future error will be predicted.

Connecting all parts:
Generally to get the result of controller the P, I and D parts added together in an equation like a * P + b * I + c * D = result. Where a, b and c are used for weighting every error. These constants are determined by testing to see how they work the best together.

# PID controller for collision avoidance
For each direction (front, right, back, left), there is an ultrasonic sensor on copter. For each sensor the PID controller will be calculated separately. Regarding to multiple tests a safe distance to achieve avoiding the collision of quadrocopter with an object has been defined, which is 100 cm. If an Objects is detected in distance closer than 100 cm, the quadrocopter starts to move away from it. This happens with the help of changing the set points of the angles alpha and beta, where these two angles describe how the quadrocopter positions in the air regarding to the X- and Y-axis. Notice that X-axis is horizontal and Y-axis is vertical.

# Height regulator
In order to measure the height an infrared sensor is used. This axis vertical to the ground is the Z-axis.
Our goal is to maintain a hight of 50 cm, which is set in the flight plan.
In order to do so the error between the setpoint and the measured vale is calculated.
If there is no error everything is fine. But if there is an error the thrust will be calculated new. This happens with the help of the last two thrust values and the last 2 error values. This formula idea is [??? Christoph fragen???]

#Modules
In order to manage different components of the project, following modules and their corresponding frequencies have been defined:  
* finken_model_sensors: 
  Filter and set the values for each sensors regarding to the row data of the measurement. The frequency of this module has been set to 3.75 Hz, since the i2c bus for receiving four sensors row data works with 15 Hz.
* wall_avoidance_controller:
 Contains the wall avoidance PID controller and has a frequency of 3.75 Hz, since this module uses the values from finke_model_sonsors.
* finken_model_system:
 Contains both the height controler and as well as telemetry. It has a frequency of 30 Hz.
* float_controller:
 Contains the acceleration calculation. It has been implemented, but not used (see [[future work]]).