#Software Project Swarm Intelligence: Avoiding Walls with Quadrocopters

![](https://github.com/dohamann/paparazzi/blob/master/image/Quadroropter%20_Fotor.jpg)

As a part of swarm intelligent software project, the task has been defined to develop an algorithm which enables the quadrocopters to fly robust and safe in an ( <math> 2 x 3 x 2.5 </math> meters) arena. For this purpose two main issues have been considered, first controlling of flying height of quadrocopters to achieve robust flight and second, to develop a controller for avoiding the wall collision. The whole project is based on Paparazzi UAV platform. <a href="https://wiki.paparazziuav.org/wiki/Main_Page" title="Paparazzi UAV">Paparazzi UAV</a> (Unmanned Aerial Vehicle) is an open-source drone hardware and software project which includes both the airborne autopilot as well as software to plan and monitor ground station mission under usage of bi-directional datalink for telemetry and control. 

#Table of contents
+ [Hardware](wiki/Hardware)
+ [Mathematical Model](wiki/Model)
  + Variables and definitions
  + Task simplification
  + Additional considerations
+ [Simulation](wiki/Simulation)
  + Set up v-rep
  + Using the scene
  + Interpreting the code
+ [Concept](wiki/Concept)
  + Height regulator
  + PID controller for collision avoidance
+ [Problems](wiki/Problems)
  + Battery compensation
  + Take Off
  + Synchronization of the modules
  + Float to Int
  + Hanging
  + Default value
+  [Future Work](wiki/Future Work)
  + Stable, softer flight behaviour
  + Several safety routines
+  [Related Link](wiki/Related Link)
  + Work Distribution
  + Videos


#Team Member
* Raziyeh Ghassemi
* Dominik Hamann
* Jan Sabsch
* Miroslav Slavchev
* Daniel Thyen