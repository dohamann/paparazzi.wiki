# Files of Interest

You will mostly modify flightplan and system-model

## Config
* conf/airframes/ovgu/quadrotor_lia_ovgu.xml
* conf/flightplans/ovgu_sonar.xml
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