#PID controller
A proportional-integral-derivative controller (PID controller) is a control loop feedback mechanism (controller) widely used in industrial control systems. A PID controller calculates an error value as the difference between a measured process variable and a desired setpoint. The controller attempts to minimize the error by adjusting the process through use of a manipulated variable.

The PID controller algorithm involves three separate constant parameters, and is accordingly sometimes called three-term control: the proportional, the integral and derivative values, denoted P, I, and D. Simply put, these values can be interpreted in terms of time: P depends on the present error, I on the accumulation of past errors, and D is a prediction of future errors, based on current rate of change. The weighted sum of these three actions is used to adjust the process via a control element such as the position of a control valve, a damper, or the power supplied to a heating element. <sup>[1](https://en.wikipedia.org/wiki/PID_controller)</sup>

#Implementation of the Wall Avoidance

Each of the four sonars of the copter is connected with one controller. Controllers of opposite sonars are weighted against each other, if both of them detect an obstacle. In a big enough arena, this should not happen.

Since an exact distance to the wall is not necessary, we don't need the compensation for a systematic error. Hence, the integral value is not used.

The error is therefore defined by the difference between the sensors current measurement and the desired target distance to walls. The desired target distance is 70 cm. Since the only requested movement is an evasive one, the error is restricted to be greater than zero. Therefore, walls don't cause any attraction to the copter.

The derivative value is calculated from the change of the last to the current error, divided by the duration of one time step.

The pd result is then defined by error * P + derivative * D. It presents the angle, to which the copter shall tilt to change his speed.

P was assigned with 2.5, and D with 0.2, which was chosen through tests.

# Height controller
In order to achieve a robust flight an special type of PID controller has been used, which considers also the time delay. The infrared sensor in the copter is used to measure the height of copter. The controller has been designed through <a href="http://www.goddardconsulting.ca/pid-control.html" title="Loop-Shaping">Loop-Shaping</a>  process.

The new thrust is calculated from the current error (_e_), the errors of the last two iterations (_e1_ and _e2_) and the calculated thrusts(_t1_ and _t2_) from the last two iterations. 

The resulting formula looks like this:

1.411765 * _t1_ - 0.411765 * _t2_ + 214.712418 * _e_ - 423.516339 * _e1_ + 208.830065 * _e2_.

This PID controller has been developed by Christoph Pahlke.

#Modules
In order to manage different components of the project, following modules and their corresponding frequencies have been defined:  
* finken_model_sensors: 
  Filter and set the values for each sensors regarding to the row data of the measurement. The frequency of this module has been set to 3.75 Hz, since the i2c bus for receiving four sensors row data works with 15 Hz.
* wall_avoidance_controller:
 Contains the wall avoidance PID controller and has a frequency of 3.75 Hz, since this module uses the values from finke_model_sonsors.
* finken_model_system:
 Contains both the height controler and as well as telemetry. Due to design of height controller, the frequency of this module has been set to 30 Hz.
* float_controller:
 Contains the acceleration calculation. It has been implemented, but not used (see [[future work]]).