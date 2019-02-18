Welcome to the Greenhouse-Controller wiki!

I am developing this to monitor and control a greenhouse; it is currently work in progress and not ready for use. Details on the hardware that you need to build to go with this will be in [Building the Hardware](https://github.com/Pete-C2/Greenhouse-Controller/wiki/Building-the-hardware).

Using the XML configuration file the system configuration is defined. Information on running the program are in [Running the Program](https://github.com/Pete-C2/Greenhouse-Controller/wiki/Running-the-program).

The key features are:
* Control relay(s) to turn on/off the heater(s), maintaining a controlled temperature.
* Display temperature from the sensor(s).
* Log temperatures, humidity and light level to a CSV file.

Minor features are:
* Ability to cope with sensor faults - turns off the heater to avoid cooking the plants!
* Configurable logging interval.
* Configurable title.

Incomplete/future features are:
* Individual temperature schedules per propagator.
* Control of lighting based on the light level reading.
* Automation of fans and heating to control air temperature.
* Automation of misting to control humidity.
* Measurement of soil moisture and automated watering/alert.