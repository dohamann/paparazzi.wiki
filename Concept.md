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
In general all P,I and D parts getting added like a*P+b*I+c*D=result. Where are a,b and c are to there to give every error a weight. These constants are determined by testing to see how they work the best together.

# PID controller for collision avoidance
For every direction (front, right, back. left)  is an ultrasonic sensor given. For each of them is a PD controller used.
If an object in 100 cm distance is detected the quadrocopter starts to move away from the object. This happens with the help of change of the setpoints from the angles alpha and beta. These two angles describe how the quadrocopter is in the air regarding  the X- and Y-axis. This axis are seen horizontal to the ground.

# Float Controller
With the help of a PID controller the acceleration for the X- and Y-axis is calculated. Where are the sonar at the front and back are used to calculate the X-axis acceleration and the left and right sonar are used for the y-axis acceleration calculation.
In order to get the acceleration for example for the X-axis first the velocity is calculated. The highest newest measured distance among the front or back sensor is taken. From this value the old measurement value is subtracted, so the old front measurement or old back measurement, whichever is the higher will be taken here. Next the acceleration is calculated with the help of an PID controller.

# Height regulator
In order to measure the hight an infra red sensor is used. This axis vertical to the ground is the Z-axis.
Our goal is to maintain a hight of XX cm.
In order to do so the error between the setpoint and the measured vale is calculated.
If there is no error everything is fine. But if there is an error the thrust will be calculated new. This happens with the help of the last two thrust values and the last 2 error values. This formula  idea is [???]