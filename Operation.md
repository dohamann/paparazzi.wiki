# Operation

## Flashing

Use the Paparazzi-Center for flashing the copters. Select flight-plan, airframe and telemetry-presets and use the build/flash-buttons on the top-center of the gui. To flash the copters they need to be in the right bootloader mode. (Just connect usb-power first and they are in the right mode)

## Telemetry Connection

<https://github.com/ovgu-FINken/bt-bridge> is used to establish a transparent connection between the Bluetooth-LE module on the copter and `/dev/pts/$number`. This pty can than be used by the paparazzi link-tool/the paparazzi-server that can be started from the Paparazzi-Center. You will usually start the link, the server and the gcs (ground control station) at once using one of the presets and then modify the path to the correct tty-device.

## Flying

Use the Remote-Controller to bring the copter into the right mode:

1. Set throttle to 0 and ap-mode to manual
2. Deactivate the killswitch - the rotors should start spinning with the copter standing still – if one motor doesn't spin give a little bit of thrust to start it up and lower the thrust again
3. Via gcs set the current flight plan block to default (0 thrust, attitude=0;0)
4. With the remotecontrol set the ap-mode to nav and give full throttle (carefully!) – the rotors should not spin up, the throttle is used as an upper limit in nav-mode (beware of that when you decide to go from nav mode to manual)
5. Start the copter from the gcs (Automatic Takeoff)
6. Land/Crash the copter – **use the kill-switch to disable the copter**

Check the battery voltage during operation. If it goes below 6.0V the battery is damaged and should not be charged again – it might start to burn/explode otherwise!

## Batteries

We use 2-Cell Lithium-Polymer-Batteries. It is important to honor the Voltage limits for the battery: 6.0V to 8.4V. To charge the batteries use the battery-charger in the lab and make sure to use the balance-mode, to set it to LiPo and to use 2S. Don't charge with more than 1Amp, otherwise the batteries will degrade faster than normally (or explode, if you overdo it).