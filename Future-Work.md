# Any unresolved issues
In every project, it can be possible that some issues could not be completely resolved or even be proceed at all, which may be caused through the time limit or less priority of this issues due to subject of the project. However, completely resolving or proceeding these issues would improve the project and in the case of this project could cause more stable flight behaviour. Accordingly, in the following a list of issues, which could be improved or  supplemented, are mentioned.
## Battery compensation
The lower the voltage of the finkens battery gets, the weaker the rotors twists. To maintain a constant thrust, is therefore usefull to compensate the voltage loss with higher rotor input.

Currently, such a battery compensation can be found in finken_model_actuators. The input is an setpoint for a thrust and the goal is to maintain this thrust, even when the battery has a low voltage.

This method is currently not perfect, so that there are still distinct differences in the thrust with different battery voltages. Future work should improve the compensation.

## Float Controller
The goal of the float controller should be to measure the acceleration for the X- and Y-axis of the quadrocopter. It already exists an implementation for this, but it does not work, because the hardware is not good enough.

The approach was to use a PID controller in order to calculate the acceleration for the X- and Y-axis. Where are the sonar at the front and back are used to calculate the X-axis acceleration and the left and right sonar are used for the Y-axis acceleration calculation.

In order to get the acceleration for example for the X-axis first the velocity is calculated. The highest newest measured distance among the front or back sensor is taken. From this value the old measurement value is subtracted, so the old front measurement or old back measurement, whichever is the higher will be taken here. 

If the acceleration is given it could be calculated where the quadrocopter would be some seconds in the future. So a better wall avoidance could maybe reached.

Update:
A flow sensor was added and this could maybe help to calculate the acceleration. This new hardware is not considered because this was added at the end of the project to the quadrocopter.

## Float to Int
The problem is that decimal point arithmetic operations can be time consuming on the embedded hardware. Right now only the simulation uses float to integer conversion. In the future the float to integer conversion could also implemented for the hardware in order to be more time efficient.

# Several safety routines
- If the quadrocopter flies into the security net the quadrocopter sill wants to rotate the rotors in order to fly. So right now the quadrocopter must be stopped with the kill switch of the remote control. So an safety routine to stop the rotors when one or rotors can not rotate would be good.

- It is not possible to control the quadrocopter when the battery voltage to low. Also when the voltage of the battery is to low it can damage the battery. So it would good if the quadrocopter can land safely on its own when the voltage of the battery is low.

- From time to time it happens that when the quadrocopter is started in idle mode not all rotors are rotating. If not all rotors rotate the balance at the Take Off is not given. This can be solved by increasing the thrust a little for a short time. So before the Take Off is started an safety routine could solve the problem.
- !!! check out what happens if the connection to the remote control is lost !!!