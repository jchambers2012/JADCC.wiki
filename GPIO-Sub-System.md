The GPIO Sub-System is split up into two tasks that run independently.  
## Check MCP (void check_MCP();)
The check MCP function runs every so often to verify that the I2C bus is working and that the MCP23017 chip(s) are responding.  If the I2C bus returns anything but a success, the function will activate a master error flag, an MCP address error and mark each sensor as offline.  The master system error flag will, in turn, trigger a system shutdown and LCD error screen.   A reboot will clear the system error. 

This function will look for MCP chips at the following address:
* 0x20 - This will be the main control board with the ESP8266
* 0x21-0x23 - This will be a control board without an ESP8266 or a PCB the is designed to expand the system
See Setting.h file to see if/check if the system has the extra MCP enabled by setting the BLOWER_CONTROL_BOARDS to a number between 2-4

## Sensor Control (void do_sensor_control();)
The sensor control function run very fast and verify the state of each button preforms debouncing and sets flag that the motor task uses to determines if the motor should be turned on or off.  The function will skip any sensors that are disabled and invert any status if the setting requires it.
