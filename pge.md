pge
***

References:  
Used in most samples to some extent.  

#pge.running()
Get the running status of the program.  
boolean = pge.running()  


Parameters:  
None.  

Returns:  
true if the program is running, false if the program is not running.  

Example:
while pge.running() do  
— rest of program  
end  

Notes:  
This method of checking the status of the program should always be used instead of an infinite loop such as ‘while true do’.  

#pge.delay  
Delay execution of the program.  

pge.delay(microseconds)  

Parameters:  
microseconds – The amount of time to delay for. There are 1,000,000 microseconds in a second.  

Returns:  
None.  

Example:  
– delay for one second  
pge.delay(1000000)  

Notes:  
None. 

#pge.version()  
Retrieve the version of PGE Lua.  

number = pge.version()  

Parameters:  
None.  

Returns:
The version of PGE Lua that is currently running.

Example:
version = pge.version()

Notes:
A return value of 1 would mean version 0.01, a return value of 237 would mean version 2.37 etc.

#pge.exit()
Explicitely exit the program.

pge.exit()

Parameters:
None.

Returns:
None.

Example:
pge.exit()

Notes:
After executing this function pge.running() would return false.

***

***

***
