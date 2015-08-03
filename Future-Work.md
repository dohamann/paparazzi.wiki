# Any unresolved issues
In every project it is possible that there are points which are not completely processed or not at all, because the time is missing or these problems are not important enough. However, the completion or the creation of solutions would improve the project. Therefore, we want to show the points which could be improved or supplemented.

## Battery compensation
The battery compensation can be found in finken_model_actuators. The input is an setpoint for a thrust and the goal is to maintain this thrust, even when the battery has a low voltage. Because the problem is, that for example a thrust of 0.5 could result in a thrust of 0.4 when the battery has a low voltage.
The goal of this fuction is that when the battery is low charged to calculate an thrust that does the wanted result.

# Stable, softer flight behaviour
- Write a new better battery compensation

# Several safety routines
- Stopping the rotors if or more can not rotate, because if the quadrocopter fly into the security net it still wants to rotate and must be stopped with the kill switch of the remote controll.
- It is not possble to controll the quadrocopter when the battery voltage to low. Also when the voltage of the battery is to low it can damage the battery. So it would good if the quadrocopter can land safely on its own when the volage of the battery is low.
- !!! check out what happens if the connection the the remote controll is lost !!!