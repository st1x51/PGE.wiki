# pge.usb
***


References:  
samples/usb.  

# pge.usb.init()  
Initialise USB.  
boolean = pge.usb.init()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.usb.init()  

Notes:  
The USB only needs initialising once.  

# pge.usb.activate()  
Activate USB.  

boolean = pge.usb.activate()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.usb.activate()  

Notes:  
The USB requires initialising via pge.usb.init() before it can be activated.  

# pge.usb.deactivate()  
Deactivate USB.  

boolean = pge.usb.deactivate()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.usb.deactivate()  

Notes:  
None.  

# pge.usb.activated()  
Check that USB is activated  

boolean = pge.usb.activated()  

Parameters:  
None.  

Returns:  
true in the USB is activated, otherwise false.  

Example:  
result = pge.usb.activated()  

Notes:  
None.  

# pge.usb.cable()  
Check if a USB cable is connected.  

boolean = pge.usb.cable()  

Parameters:  
None.  

Returns:  
true if the USB cable is connected, otherwise false.  
  
Example:  
result = pge.usb.cable()  

Notes:
None.  
  
# pge.usb.established()  
Check if a USB connection is established.  

boolean = pge.usb.established()  

Parameters:  
None.  

Returns:  
true if the USB connection is established, otherwise false.  

Example:  
result = pge.usb.established()  

Notes:  
None.  

# pge.usb.shutdown()  
Shutdown USB.  

boolean = pge.usb.shutdown()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.usb.shutdown()  

Notes:  
None.  
