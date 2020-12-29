Run the program with the command:
* python3 greenhouse.py

The XML configuration file should be self-explanatory. The following should be noted:
* Multiple propagator definitions are possible.
* Multiple lighting definitions are possible (but not tested).
* When used in sunrise simulation mode, it is necessary to included the three default schedules. The second schedule is replaced each day with a new simulated sunrise time.
* A single air heating definition is accepted.
* "ENABLED" value is Enabled or Disabled.
* "STATUS" value for lighting is On or Off.
* "TIME" value has only been tested for HH:MM.
* Temperature parameters have only been tested for Centigrade units.
* "CALIBRATE" value should be set to the actual temperature for which a "MEASURED" value is the reported temperature.
* Parameters are not validated.

Command line options:
* --debug: Display information on measurements and system operation. Requires either a monitor connected or a remote session.
* --display-config: Display the configuration as read from the XML file. Requires either a monitor connected or a remote session. Likely to scroll off the screen, so requires the user to scroll the screen back to view all the configuration.
* --test-hardware: Run through a self-test of the hardware, using the configuration as read from the XML file. Reads all sensors and displays measurements. Switches every relay on and off with a delay to allow observation. Includes ability to test hardware that is built but not yet used in any sensor control.