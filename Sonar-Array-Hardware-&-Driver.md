The Order and Assignment of the Sonars should always be (clockwise starting with Front)

1. Front 0x71 
2. Right 0x72 
3. Back  0x73 
4. Left  0x74 

they are usually set in conf/modules/sonar_array_i2c.xml like this

    <define name="SONAR_ADDR_FRONT" value="0x71" description="set i2c peripheral (default: i2c0)"/>
    <define name="SONAR_ADDR_RIGHT" value="0x72" description="set i2c peripheral (default: i2c0)"/>
    <define name="SONAR_ADDR_BACK" value="0x73" description="set i2c peripheral (default: i2c0)"/>
    <define name="SONAR_ADDR_LEFT" value="0x74" description="set i2c peripheral (default: i2c0)"/>

this file is then loaded in the airframe configuration

		<load name="sonar_array_i2c.xml">
			<define name="SONAR_I2C_DEV" value="i2c2"/>
			<define name="USE_I2C2" />
		</load>

The driver for sonar sensors is locateted in sw/airborne/modules/sonar_array.c (and the corresponding header).
It reads all sonar sensors after each other and computes failsave-attidutes if the copter gets to close to a wall.
The attitude is computed with a p-d-controller so the copter gets away from the wall slower than it flew toward it. (Hence the d value)