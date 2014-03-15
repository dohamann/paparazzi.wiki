The driver for sonar sensors is locateted in sw/airborne/modules/sonar_array.c (and the corresponding header).
It reads all sonar sensors after each other and computes failsave-attidutes if the copter gets to close to a wall.
The attitude is computed with a p-d-controller so the copter gets away from the wall slower than it flew toward it. (Hence the d value)