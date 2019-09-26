The GPIO Sub-System is split up into two tasks that run independently.  
## Check MCP (void check_MCP();)
The check MCP function runs every so often to verify that the I2C bus is working and that the MCP23017 chip(s) are responding.  If the I2C bus returns anything but a success, the function will activate a master error flag, an MCP address error and mark each sensor as offline.  The master system error flag will, in turn, trigger a system shutdown and LCD error screen.   A reboot will clear the system error. 

This function will look for MCP chips at the following address:
* 0x20 - This MPC will do zones 1-3, sensors 1-15
* 0x21 - This MCP will do zones 4-6, sensor 16-30
* 0x22 - This MCP will do zones 7-9, sensor 31-45
* 0x23 - This MCP will do zones 10-12, sensor 46-60

## Sensor Control (void do_sensor_control();)
The sensor control function run very fast and verify the state of each button preforms debouncing and sets flag that the motor task uses to determines if the motor should be turned on or off.  The function will skip any sensors that are disabled and invert any status if the setting requires it.
