## Variables and definitions

This model is based on three dimensions and all terms and definitions will be introduced according to them.  
**x**-axis:  
Main angle: **roll**  
Corresponding angle: **pitch (alpha)**  
Corresponding directions: **front, back** (positive pitch yields acceleration towards front)  
**y**-axis:  
Main angle: **pitch**  
Corresponding angle: **roll (beta)**  
Corresponding directions: **right, left** (positive roll yields acceleration towards right)  
**z**-axis:  
Main angle: **yaw (gamma)**  
Corresponding directions: **up, down**  


Pitch, roll and yaw are known as (respectively) alpha, beta and gamma. Therefore a simple naming scheme can be imposed on variables corresponding to triangular functions, e.g:  
tan(pitch) = tan(alpha), or **tanA** for short (similarly: **sinA, cosA**).  
In the same manner: **tanB, sinB, cosB** for roll.  
Rotations along the main angles are directly related to the x-, y- and z-components of acceleration. Thus, the axes themselves can be used for naming variables, e.g:  
pitch affects the x-component of acceleration (a_x), hence tan(pitch) can be marked as **tanX**.  

## Task simplification

The quadcopter will maintain a constant height. Therefore motors should generate such force F, that its z-component should be equal to the gravitational force.  
F_z = G  
:<math>a_z * m = g * m </math>

**a_z = g**  
Let tanA = tan(pitch) and tanB = tan(roll), then:  
x-axis: **a_x = a_z * tanA = g * tanA**  
y-axis: **a_y = a_z * tanB = g * tanB**  
Therefore, as long as the robot maintains constant height, acceleration in x and y can be directly manipulated by pitch and roll. This allows the flight control to be divided in two significantly simpler tasks:  
1. Vertical control  
This task can be solved via simple PID (or PD) controller: adjust throttle according to the difference between current and desired height.  
2. Planar (x,y) control   
Since a_x = g * tanA, there is a simple linear dependency (assume g is constant). It is possible to control the finken's behavior on the x-axis with a PID (or PD) controller.  
The same holds for y-axis.

## Additional considerations

1. PID and PD controllers:  
In certain cases it is desirable to limit the possible output range of a PID controller. E.g, limit the throttle correction from -30 to 30, as higher values may be harmful to the motors.  
This may cause an [integral windup](https://en.wikipedia.org/wiki/Integral_windup) if the controller uses I-component. This implies the introduction of a method to set boundaries for output values and automatically reset the I-coefficient to 0.  
Another point of consideration are derivatives. If the output function is clipped, e.g  
......  min, if x < min  
f(x) =  x, if min <= x < max  
......  max, if max <= x  
then it has no derivative in the points x = min and x = max. Instead of clipping, the output is to be approximated via a sigmoid function.  

2. Decimal point arithmetic:  
Under the current circumstances floating-point arithmetic operations on the embedded hardware may be significantly time consuming. This poses a risk to hinder the overall performance of the system. In order to avoid this, all values can be converted to integers.



