# Height regulator

# PID controller for collision avoidance

A proportional-integral-derivative controller (PID controller) is a control loop feedback mechanism (controller) widely used in industrial control systems. A PID controller calculates an error value as the difference between a measured process variable and a desired setpoint. The controller attempts to minimize the error by adjusting the process through use of a manipulated variable.

The PID controller algorithm involves three separate constant parameters, and is accordingly sometimes called three-term control: the proportional, the integral and derivative values, denoted P, I, and D. Simply put, these values can be interpreted in terms of time: P depends on the present error, I on the accumulation of past errors, and D is a prediction of future errors, based on current rate of change. The weighted sum of these three actions is used to adjust the process via a control element such as the position of a control valve, a damper, or the power supplied to a heating element. <sup>[1](https://en.wikipedia.org/wiki/PID_controller)</sup>

## Implementation
* P - present error:

   * This is the current measurement from the sensor.
* I - past error:

   * with the help of a ringbuffer the past 6 values are getting saved and will be updated with each messurement.
* D - prediction of future errors:

   * With the help of the past errors, form the I part, and an counter that counts the time the future error wll be predicted.

Connecting all parts:
In genearl all P,I and D parts getting added like a'*'P+b*I+c*D=result. Where are a,b and c are to there to give every error a wight. These constants are determined by testing to see how they work the best together.

# Float Controller