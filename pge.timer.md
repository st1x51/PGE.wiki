# pge.timer
***
References:    
samples/mathbenchmark.  

# pge.timer.create()  
Create a new timer object.  
object = pge.timer.create()  

Parameters:  
None.  

Returns:  
nil if the timer could not be created, otherwise the timer object.  

Example:  
mytimer = pge.timer.create()  

if not mytimer then  
error(“Failed to create timer.”)  
end  
  
Notes:  
None.  

# pge.timer.update()  
Update a timer object.  

pge.timer.update(timer)  

Parameters:  
timer – A timer object.  

Returns:  
None.  
  
Example:  
pge.timer.update(mytimer)  

Notes:  
You can also use mytimer:update() instead of pge.timer.update(mytimer).  

# pge.timer.getdelta()  
Get the delta time of a timer object.  

number = pge.timer.getdelta(timer)  

Parameters:  
timer – A timer object.  

Returns:  
The delta time of the timer.  

Example:  
delta = pge.timer.getdelta(mytimer)  

Notes:  
You can also use delta = mytimer:getdelta() instead of delta = pge.timer.getdelta(mytimer).  

# pge.timer.peekdelta()  
Peek at the delta time of a timer object (without updating).  

number = pge.timer.peekdelta(timer)  

Parameters:  
timer – A timer object.  

Returns:  
The delta time of the timer.  

Example:  
delta = pge.timer.peekdelta(mytimer)  

Notes:  
You can also use delta = mytimer:peekdelta() instead of delta = pge.timer.peekdelta(mytimer).  

# pge.timer.totaltime()  
Get the total time the timer has been running since it was created.  

number = pge.timer.totaltime(timer)  

Parameters:  
timer – A timer object.  

Returns:  
The total time the timer has been running since it was created.  

Example:  
totaltime = pge.timer.totaltime(mytimer)  

Notes:  
You can also use totaltime = mytimer:totaltime() instead of totaltime = pge.timer.totaltime(mytimer).  
