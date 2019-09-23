The GPIO Sub-System is split up into two tasks that run independently.  
## Check MCP (void check_MCP();)
The check MCP function runs every so often to verify that the I2C bus is working and that the MCP23017 chip is responding.  If the I2C bus returns anything but a success, the function will activate a master error flag, an MCP address error and mark each sensor as offline.  The master system error flag will, in turn, trigger a system shutdown and LCD error screen.   A reboot will clear the system error. 
## Sensor Control (void do_sensor_control();)
The sensor control function run very fast and verify the state of each button preforms debouncing and sets flag that the motor task uses to determines if the motor should be turned on or off.  The function will skip any sensors that are disabled and invert any status if the setting requires it.
