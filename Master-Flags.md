These flag below controls the overall state of the system.  They control what relay should be on, whether the motor should be on and what should be displayed on the LCD panel.

## bool master_stop = false;
The Master Stop flag is used in the event the motor must be stopped and not restarted.  The RED button will set the flag if require_green flag is set.  No amount of sensors requesting the motor on can over ride this flag; only the GREEN button can reset this flag to allow the motor to return to normal operations.
## bool master_blower_on = false;
The Master Blower On flag will be set to true if any sensor requests that the motor needs to be turned on.
## bool master_blower_off = false;
### The flag overrides the Blower ON flag.
The Master Blower Off flag will be set if any sensor requests the motor to be turned off.  This flag is used for sensors that are used for an interlocked such as the dust collector door being opened or wast bin is missing from under the collector.
## bool master_error = false;
The Master Error flag will be set if the system detects any logic or hardware error.  A system reset is needed to clear this flag.
## bool master_f1_on = false;
The Master F1 flag controls the function 1 relay. This relay can be used to indicated system status or errors, such as an interlock issue on the blower doors
## bool master_f2_on = false;
### This flag is ignored if motor_f2 is set
The Master F2 flag controls the function 2 relay. This relay can be used to indicated system status or errors, such as an interlock issue on the blower doors
## bool motor_f2 = false;
This flag tells the system that the function 2 relay controls a contactor that will turn on/off the motor.
