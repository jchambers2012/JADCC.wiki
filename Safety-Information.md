### :warning: WARNING BEFORE PROCEEDING :warning: 
**YOU CAN BE ELECTROCUTED OR CAUSE BODILY HARM TO YOURSELF OR SOMEONE ELSE IF YOU DON'T KNOW WHAT YOU ARE DOING!**

**This project and I, the developer(s), do not take any responsibility for and we are not liable for any damage caused through use this system, be it indirect, special, incidental or consequential damages (including but not limited to damages for loss of business/home, loss of profits, interruption or the like, and/or loss of life).**

**All work produced by developers is provided “AS IS”. Developers make no warranties, expressed or implied, and hereby disclaims all implied warranties, including any warranty of merchantability and warranty of fitness for a particular purpose.  Developers are working as hobbyists.  It should never be assumed that they are trained or knowledgeable to give safety, electrical, or any other advice.**

Make sure you understand the risk of connecting a control system that can remotely control your blower system or other motors.  This system does not contain any hardware interlocks or watchdog system.  Make sure to contact an electrician when working with high voltage.  

**YOU ARE RESPONSIBLE** for your own safety and the proper operation of **YOUR** SYSTEM.  **YOU** are responsible to make sure the system is set up and meets any and all safety standards, electrical code and any and all codes of your local jurisdiction.

## Lack of Interlocking and Fail-Safe Operations
**The firmware and hardware does not contain any fail-safe systems or interlocks.**  It should never be used as part of a life safety system or control system where human lives depend on its safe or continual operation.  This control board should not be used as or in an emergency stop system.  Your dust collection system motor must contain its own emergency stop and isolation system to both safely power it off and perform maintenance.

### Firmware Hardware Checks
The firmware will perform basic checks on its self and external components to try and operate as best it can.  Bypassing any of these checks or redundant internal flags is not advised.

# Maintenance
When performing any maintenance on the system; make sure to isolate the controller from the dust collection system and/or motor(s).  It should be common practice to perform a “Lockout/Tagout” of both the motor's power and the controller's high voltage plugs, panels and/or breakers.  This will prevent any accidental starting of the motor and/or electrocution while working on the controller, dust collector, or motor.

This includes but not limited to:
* Adding a new sensor board
* Removing a sensor board
* Emptying the dust collector
* Replacing parts on the dust collector
* Expanding dust collector tubing
* Removing sections of the dust collector
* Servicing equipment that uses the system