# Files of Interest

You will mostly modify flightplan and system-model

## Config
* conf/airframes/ovgu/quadrotor_lia_ovgu.xml
  - in the teststand use teststand.xml
  - the copter will not be able to fly with the teststand config!
* conf/flightplans/ovgu_sonar.xml
  - ovgu_test_height_control.xml - flightplan for teststand
* conf/telemetry/ultrasound_rotorcraft.xml / conf/messages.xml
* conf/modules (module configs)

## Modules
* most important: finken_model
* sonar_array_i2c
* finken_ir_adc

## Source
* sw/airborne/modules/finken_model/finken_model_system.c
  - horizontal and vertical control set points
  - system state estimation
* other module implementations (i.e. sensor-drivers)