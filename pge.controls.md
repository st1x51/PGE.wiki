# pge.controls
***
  

References:  
Most samples use pge.controls to some extent. Dedicated sample in samples/controls  

# pge.controls.update()  
Update the controls.  
pge.controls.update()  

Parameters:  
None.  

Returns:  
None.  

Example:  
pge.controls.update()  

Notes:  
Should be updated once per loop before the controls are read by using pge.controls.pressed() or similar functions.  

# pge.controls.enable()  
Enable the controls.  
pge.controls.enable()  

Parameters:  
None.  

Returns: 
None. 

Example: 
pge.controls.enable()  

Notes:  
Controls are enabled by default. This function should be used to re-enable controls that have been disabled by pge.controls.disable(). 
 
# pge.controls.disable()  
Disable the controls.  
pge.controls.disable()  

Parameters:  
None.  

Returns:  
None. 

Example:  
pge.controls.disable()  

Notes:  
Controls are enabled by default. Use this function to disable controls being read.  

# pge.controls.pressedany()  
Check if ANY buttons have been pressed. 
boolean = pge.controls.pressedany()  

Parameters:  
None.  

Returns:  
true if any button has been pressed, false if no buttons have been pressed.  

Example: 
pressed = pge.controls.pressedany()  

Notes:  
None.  

# pge.controls.heldany()  
Check if ANY buttons are held.  
boolean = pge.controls.heldany() 

Parameters:  
None.  

Returns: 
true if any button is held, false if no buttons are held. 

Example: 
held = pge.controls.heldany()  

Notes:  
None. 

# pge.controls.releasedany() 
Check if ANY buttons are released.  
boolean = pge.controls.releasedany()  

Parameters:  
None.  

Returns:  
true if any button is released, false if no buttons are released.  

Example:  
released = pge.controls.releasedany()  

Notes:  
None  

# pge.controls.pressed()  
Check which buttons are pressed.  
boolean = pge.controls.pressed(buttons)  

Parameters:  
buttons – One or more of the following: PGE_CTRL_SELECT, PGE_CTRL_START, PGE_CTRL_UP, PGE_CTRL_DOWN, PGE_CTRL_LEFT, PGE_CTRL_RIGHT, PGE_CTRL_CROSS, PGE_CTRL_CIRCLE, PGE_CTRL_TRIANGLE, PGE_CTRL_SQUARE, PGE_CTRL_RTRIGGER, PGE_CTRL_LTRIGGER.  

Returns:  
true if the buttons given are pressed, otherwise false. 
  
Example:  
if pge.controls.pressed(PGE_CTRL_CROSS) then  
-- Handle pressed event here  
end  

Notes:  
You can check for simultaneous button presses by adding the values together ie. pge.controls.pressed(PGE_CTRL_CROSS + PGE_CTRL_UP) would only return true if BOTH buttons were pressed.  

# pge.controls.held()  
Check which buttons are held.  
boolean = pge.controls.held(buttons)  

Parameters:  
buttons – One or more of the following: PGE_CTRL_SELECT, PGE_CTRL_START, PGE_CTRL_UP, PGE_CTRL_DOWN, PGE_CTRL_LEFT, PGE_CTRL_RIGHT, PGE_CTRL_CROSS, PGE_CTRL_CIRCLE, PGE_CTRL_TRIANGLE, PGE_CTRL_SQUARE, PGE_CTRL_RTRIGGER, PGE_CTRL_LTRIGGER.  

Returns:  
true if the buttons given are held, otherwise false.  

Example:  
if pge.controls.held(PGE_CTRL_CROSS) then  
-- Handle held event here  
end   

Notes:  
You can check for simultaneous buttons being held by adding the values together ie. pge.controls.held(PGE_CTRL_CROSS + PGE_CTRL_UP) would only return true if BOTH buttons were held.  

# pge.controls.released()  
Check which buttons are released.  
boolean = pge.controls.released(buttons)  

Parameters:  
buttons – One or more of the following: PGE_CTRL_SELECT, PGE_CTRL_START, PGE_CTRL_UP, PGE_CTRL_DOWN, PGE_CTRL_LEFT, PGE_CTRL_RIGHT, PGE_CTRL_CROSS, PGE_CTRL_CIRCLE, PGE_CTRL_TRIANGLE, PGE_CTRL_SQUARE, PGE_CTRL_RTRIGGER, PGE_CTRL_LTRIGGER.  

Returns:  
true if the buttons given are released, otherwise false.  

Example:  
if pge.controls.released(PGE_CTRL_CROSS) then  
-- Handle released event here  
end  

Notes:  
You can check for simultaneous buttons being held by adding the values together ie.   pge.controls.released(PGE_CTRL_CROSS + PGE_CTRL_UP) would only return true if BOTH buttons were released.  

# pge.controls.analogx()  
Retrieve the analog position on the X axis.  
number = pge.controls.analogx()  

Parameters:  
None.  

Returns:  
The position of the analog on the X axis between -127 and 128, -127 being fully left and 128 being fully right.  

Example:  
if pge.controls.analogx() < -50 then  
-- Handle analog being 'left' event here  
end  

Notes:  
It is important to allow for a deadzone when reading the analog controls. Because of how the analog works you should check the value returned is less than or greater than a certain value, allowing enough of a deadzone for the analog resting position.  

# pge.controls.analogy()  
Retrieve the analog position on the Y axis.  
number = pge.controls.analogy()  

Parameters:  
None.  

Returns:  
The position of the analog on the Y axis between -127 and 128, -127 being fully up and 128 being fully down.  

Example:  
if pge.controls.analogy() < -50 then  
-- Handle analog being 'up' event here  
end  

Notes:  
It is important to allow for a deadzone when reading the analog controls. Because of how the analog works you should check the value returned is less than or greater than a certain value, allowing enough of a deadzone for the analog resting position.  

# pge.controls.analogangle()
Retrieve the analog angle.  
number = pge.controls.analogangle()  

Parameters:  
None.  

Returns:  
The angle of analog stick, in radians.  

Example:  
angle = pge.controls.analogangle()  

Notes:  
None.  

# pge.controls.analogmag() 
Retrieve the analog magnitude.  
number = pge.controls.analogmag()  

Parameters:  
None.  

Returns:  
The magnitude of the analog stick between 0.0 and 1.0.  

Example:  
magnitude = pge.controls.analogmag()  

Notes:  
None.  
