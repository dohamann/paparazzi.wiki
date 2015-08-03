# Any unresolved issues
In every project it is possible that there are points which are not completely processed or not at all, because the time is missing or these problems are not important enough. However, the completion or the creation of solutions would improve the project and can result in a stable flight behaviour. Therefore, we want to show the points which could be improved or supplemented.

## Battery compensation
The battery compensation can be found in finken_model_actuators. The input is an setpoint for a thrust and the goal is to maintain this thrust, even when the battery has a low voltage. Because the problem is, that for example a thrust of 0.5 could result in a thrust of 0.4 when the battery has a low voltage.
The goal of this fuction is that when the battery is low charged to calculate an thrust that does the wanted result.

## Float Controller
With the help of a PID controller the acceleration for the X- and Y-axis is calculated. Where are the sonar at the front and back are used to calculate the X-axis acceleration and the left and right sonar are used for the y-axis acceleration calculation.
In order to get the acceleration for example for the X-axis first the velocity is calculated. The highest newest measured distance among the front or back sensor is taken. From this value the old measurement value is subtracted, so the old front measurement or old back measurement, whichever is the higher will be taken here. Next the acceleration is calculated with the help of an PID controller.

## Float to Int

# Several safety routines
- Stopping all rotors if one or more can not rotate, because if the quadrocopter fly into the security net it still wants to rotate and must be stopped with the kill switch of the remote controll.

- It is not possble to controll the quadrocopter when the battery voltage to low. Also when the voltage of the battery is to low it can damage the battery. So it would good if the quadrocopter can land safely on its own when the volage of the battery is low.
- !!! check out what happens if the connection the the remote controll is lost !!!