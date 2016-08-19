# pge.font
***

References:  
samples/font, samples/file.  

# pge.font.load()  
Load a TTF font.  
object = pge.font.load(filepath, pixelsize, [memorylocation])  

Parameters:  
filepath – The path to the TTF font to load.  
pixelsize – The pixel size of the font to create.  
memorylocation – Optional argument. Either PGE_RAM to load to RAM or PGE_VRAM to load to VRAM. Defaults to PGE_RAM if omitted.  

Returns:  
nil if the font could not be loaded, otherwise the font object.  

Example:  
verdana12 = pge.font.load(“verdana.ttf”, 12, PGE_RAM)  

if not verdana12 then  
error(“Failed to load font.”)  
end  

Notes:  
VRAM space is limited, but gives better speed. Use it carefully.  

# pge.font.loadmemory()  
Load a TTF font from a memory stream.  

object = pge.font.loadmemory(data, pixelsize, memorylocation)  

Parameters:  
data – The TTF data in memory  
pixelsize – The pixel size of the font to create.  
memorylocation – Optional argument. Either PGE_RAM to load to RAM or PGE_VRAM to load to VRAM. Defaults to PGE_RAM if omitted.  

Returns:  
nil if the font could not be loaded, otherwise the font object.  

Example:  
verdana12 = pge.font.loadmemory(fontdata, 12, PGE_RAM)  

if not verdana12 then  
error(“Failed to load font.”)  
end  
   
Notes:  
VRAM space is limited, but gives better speed. Use it carefully.  

# pge.font.activate()  
Activate a font, ready for drawing.  

pge.font.activate(font)  

Parameters:  
font – A font object.  

Returns:  
None.  

Example:  
pge.font.activate(verdana12)  

Notes:  
You can also use verdana12:activate() instead of pge.font.activate(verdana12).  

# pge.font.print()  
Print text using the specified font object.  

number = pge.font.print(font, x, y, color, text)  

Parameters:  
font – A font object.    
x – The x position of the text.  
y – The y position of the text.  
color – The color of the text.  
text – The text to print.  

Returns:  
The width of the text that is printed, in pixels.  

Example:  
white = pge.gfx.createcolor(255, 255, 255)  
pge.font.print(verdana12, 10, 10, white, “Some Text”)  

Notes: 
You can also use verdana12:print(10, 10, white, “Some Text”) instead of pge.font.print(verdana12, 10, 10, white, “Some Text”).  
 
# pge.font.printcenter()  
Print horizontally centered text using the specified font object.  

number = pge.font.printcenter(font, y, color, text)  

Parameters:  
font – A font object  
y – The y position of the text.  
color – The color of the text.  
text – The text to print.  

Returns:  
The width of the text that is printed, in pixels.  

Example:  
white = pge.gfx.createcolor(255, 255, 255)  
pge.font.printcenter(verdana12, 10, white, “Some Text”)  

Notes:  
You can also use verdana12:printcenter(10, white, “Some Text”) instead of pge.font.printcenter(verdana12, 10, white, “Some Text”).  

# pge.font.measure()  
Measure the width of text as if it were printed by the specified font object.  

number = pge.font.measure(font, text)  

Parameters:  
font – A font object.  
text – The text to measure.  

Returns:  
The width of the text as if it were printed, in pixels.  

Example:  
width = pge.font.measure(verdana12, “Some Text”)  

Notes:  
You can also use verdana12:measure(“Some Text”) instead of pge.font.measure(verdana12, “Some Text”).  

# pge.font.height()  
Returns the height of the largest character in the specified font object.  

number = pge.font.height(font)  
  
Parameters:    
font – A font object.  

Returns:  
The height of the largest character in the specified font object.  

Example:  
height = pge.font.height(verdana12)  

Notes:  
You can also use verdana12:height() instead of pge.font.height(verdana12).  
