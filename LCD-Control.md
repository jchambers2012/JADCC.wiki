LCD sub-system is split up into two tasks the run independently.  This is done to keep the loops tight unless the LCD screen needs to be re-drawn. 
## LCD Control (void run_lcd_control();)
This function looks at all internal flags to determine what screen needs to be view to the end-user.  It is designed to be fast and set its own internal flags.  The function will set the lcd_screen_next with what every screen need to be displayed. 
## LCD Draw (void run_lcd_draw();)
This function will run at the lowest priority as GPIO and Motor control need to always need to be executaed above (re-)drawing the display.  If the LCD screen is delayed in its updating it will not affect the stability of the system as motor control is much more important.  The display will also update the lcd_screen_next in the event of animations or to loop though different pages of information.
