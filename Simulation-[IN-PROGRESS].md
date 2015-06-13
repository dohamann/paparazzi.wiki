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