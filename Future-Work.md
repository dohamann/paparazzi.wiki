# Unresolved issues
In every project, it can be possible that some issues could not be completely resolved or even be proceed at all, which may be caused through the time limit or less priority of this issues due to subject of the project. However, completely resolving or proceeding these issues would improve the project and in the case of this project could cause more stable flight behaviour. Accordingly, in the following a list of issues, which could be improved or  supplemented, are mentioned.
## Battery compensation
The lower the voltage of the finkens battery gets, the weaker the rotors twists. To maintain a constant thrust, is therefore usefull to compensate the voltage loss with higher rotor input.

Currently, such a battery compensation can be found in finken_model_actuators. The input is an setpoint for a thrust and the goal is to maintain this thrust, even when the battery has a low voltage.

This method is currently not perfect, so that there are still distinct differences in the thrust with different battery voltages. Future work should improve the compensation.

## Float Controller
When avoiding the collision with a wall old versions of the algorithm would make a hard turn by accelerating in the opposite direction but without slowing the quadrocopter down afterwards. This resulted in the copter getting faster after every turn until it was to fast to react timely.

The goal of the float controller was to reduce movement of the quadrocopter on the x and y-axis too nearly standing still (hence float). That may have stabilised the idle drift of sub-optimally calibrated copters and more importantly slowed the copter down after an evasion.

It already exists an implementation for this, but is unreliable and unstable because of the inaccurate sensors.
As the float controller tries to set the velocities vx and vy to 0 it has to somehow measure the those.
The current version of the quadrocopter has an inertial sensor which could integrate the acceleration to obtain the velocity. But that approach would not be long-time stable.

Alternatively the velocity can be approximated as the difference in distance between to timesteps as measured by the sonars. Additionally when calculating the velocity for an axis the sonar on the side with the lower current distance was used as the sensors have higher accuracy at small distances. 
Though this slightly stabilised idle drifting, it disturbed the motion of the copter even more when it became more active.

This may be accounted for the sonars being generally quite inaccurate and also measuring higher distances when the quadrocopter flies at an angle.

Update:
A flow sensor was experimentally added to one of the FINken which should obtain a better velocity measurement. This new hardware is not considered because this was added at the end of the project to the quadrocopter.

## Float to Int
The problem is that decimal point arithmetic operations can be time consuming on the embedded hardware. Right now only the simulation uses float to integer conversion. In the future the float to integer conversion could also implemented for the hardware in order to be more time efficient.

# Safety routines
- If the quadrocopter flies into the security net the quadrocopter still rotates its rotors. So right now the quadrocopter must be stopped manually with the kill switch of the remote control. A safety routine to automatically stop the rotors when one or more rotors can not rotate could prevent motor damage.

- It is not possible to control the quadrocopter when the battery voltage to low. Also when the voltage of the battery is to low it can damage the battery. So it would good if the quadrocopter can land safely on its own when the voltage of the battery is low.

- From time to time it happens that when the quadrocopter is started in idle mode not all rotors are rotating. If not all rotors rotate the balance at the Take Off is not given. This can be solved by increasing the thrust a little for a short time. So before the Take Off is started an safety routine could solve the problem.