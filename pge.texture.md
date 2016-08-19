# pge.texture
***

References:  
samples/graphics/advancedtextures, samples/graphics/fade, samples/graphics/rendertotexture, samples/graphics/rotation, samples/graphics/sprites.  

# pge.texture.load()  
Load a PNG image.  
object = pge.texture.load(filename, [memorylocation], [swizzle])  

Parameters:  
filename – The name of the PNG image to load.  
memorylocation – Optional argument. Either PGE_RAM to load to RAM or PGE_VRAM to load to VRAM. Defaults to PGE_RAM if omitted.  
swizzle – Optional argument. A boolean representing whether to swizzle the texture or not. Defaults to true if omitted.  

Returns:  
nil if the image could not be loaded, otherwise the texture object.  

Example:  
mytexture = pge.texture.load(“somefile.png”, PGE_RAM, true)  
  
if not mytexture then  
error(“Failed to load image.”)  
end  
  
Notes:  
VRAM space is limited, but gives better speed. Use it carefully. Always set swizzle to true unless you are manually manipulating the color values of the texture as it greatly increases drawing performance.  

# pge.texture.loadmemory()  
Load a PNG image from a memory stream.  

object = pge.texture.loadmemory(data, [memorylocation], [swizzle])  

Parameters:  
data – The PNG data in memory  
memorylocation – Optional argument. Either PGE_RAM to load to RAM or PGE_VRAM to load to VRAM. Defaults to PGE_RAM if omitted.  
swizzle – Optional argument. A boolean representing whether to swizzle the texture or not. Defaults to true if omitted.  

Returns:  
nil if the image could not be loaded, otherwise the texture object.  

Example:  
mytexture = pge.texture.loadmemory(imagedata, PGE_RAM, true)  

if not mytexture then  
error(“Failed to load image.”)  
end  

Notes:  
VRAM space is limited, but gives better speed. Use it carefully. Always set swizzle to true unless you are manually manipulating the color values of the texture as it greatly increases drawing performance.  

# pge.texture.activate()  
Activate a texture, ready for drawing.  

pge.texture.activate(texture)  

Parameters:  
texture – A texture object.  

Returns:  
None.  

Example:  
pge.texture.activate(mytexture)  

Notes:  
You can also use mytexture:activate() instead of pge.texture.activate(mytexture).  

# pge.texture.create()  
Create a new, empty texture object.  

object = pge.texture.create(width, height, [format], [memorylocation])  

Parameters:  
width – The width of the texture.  
height – The height of the texture.  
format – Optional argument. One of PGE_PIXEL_FORMAT_5650, PGE_PIXEL_FORMAT_5551, PGE_PIXEL_FORMAT_4444, PGE_PIXEL_FORMAT_8888, PGE_PIXEL_FORMAT_T4, PGE_PIXEL_FORMAT_T8, PGE_PIXEL_FORMAT_T16 or PGE_PIXEL_FORMAT_T32.   Defaults to PGE_PIXEL_FORMAT_8888 if omitted.  
memorylocation – Optional argument. Either PGE_RAM to load to RAM or PGE_VRAM to load to VRAM. Defaults to PGE_RAM if omitted.  

Returns:  
nil if the texture could not be created, otherwise the texture object.  

Example:  
mytexture = pge.texture.create(100, 200, PGE_PIXEL_FORMAT_8888, PGE_RAM)  

if not mytexture then  
error(“Failed to create texture.”)  
end  
  
Notes:  
None.  

# pge.texture.draweasy()  
Draw a texture object.  

pge.texture.draweasy(texture, x, y, [rotation], [alpha])  

Parameters:  
texture – A texture object.  
x – The x position on screen to draw the (top left corner of the) texture.  
y – The y position on screen to draw the (top left corner of the) texture.  
rotation – Optional argument. The rotation to be applied to the texture, in radians. If omitted defaults to 0.  
alpha – Optional argument. The transparency of the texture. Accepts values between 0 and 255, 0 being fully   transparent and 255 being fully opaque. If omitted defaults to 255 (fully opaque).  

Returns:  
None.  

Example:  
– Draw a texture at 10, 10. Rotate by 1.07 radians at half transparency.  
pge.texture.draweasy(mytexture, 10, 10, 1.07, 127)  

Notes:  
You can also use mytexture:draweasy(10, 10, 1.07, 127) instead of pge.texture.draweasy(mytexture, 10, 10, 1.07, 127).  

# pge.texture.draw()  
Draw a texture object.  

pge.texture.draw(texture, x, y, [width], [height], [texstartx], [texstarty], [texendx], [texendy], [rotation], [alpha])  

Parameters:  
texture – A texture object.  
x – The x position on screen to draw the (top left corner of the) texture.  
y – The y position on screen to draw the (top left corner of the) texture.  
width – Optional argument. The width to draw the texture. If omitted defaults to the actual width of the texture.  
height – Optional argument. The height to draw the texture. If omitted defaults to the actual height of the texture.  
texstartx – Optional argument. Specifies the start x position within the texture. If omitted defaults to 0.  
texstarty – Optional argument. Specifies the start y position within the texture. If omitted defaults to 0.  
texendx – Optional argument. Specifies the end x position relative to texstartx. If omitted defaults to the width of the texture.  
texendy – Optional argument. Specifies the end y position relative to texstarty. If omitted defaults to the height of the texture.  
rotation – Optional argument. The rotation to be applied to the texture, in radians. If omitted defaults to 0.  
alpha – Optional argument. The transparency of the texture. Accepts values between 0 and 255, 0 being fully transparent and 255 being fully opaque. If omitted defaults to 255 (fully opaque).  

Returns:  
None.  

Example:  
– Draw a texture at 10, 10. 32 pixels wide, 32 pixels in height using a 32×32 section of the texture. Rotate by 1.07 radians at half transparency.  
pge.texture.draw(mytexture, 10, 10, 32, 32, 0, 0, 32, 32, 1.07, 127)  

Notes:  
You can also use mytexture:draw(10, 10, 32, 32, 0, 0, 32, 32, 1.07, 127) instead of pge.texture.draw(mytexture, 10, 10, 32, 32, 0, 32, 0, 32, 1.07, 127). See the advancedtextures sample for full details on how this function can be used.  

# pge.texture.width()  
Retrieve the width of the texture.  

number = pge.texture.width(texture)  

Parameters:  
texture – A texture object.  

Returns:  
The width of the texture.  

Example:  
width = pge.texture.width(mytexture)  

Notes:  
You can also use width = mytexture:width() instead of width = pge.texture.width(mytexture).  

# pge.texture.height()  
Retrieve the height of the texture.  

number = pge.texture.height(texture)  

Parameters:  
texture – A texture object.  

Returns:  
The height of the texture.  

Example:  
height = pge.texture.height(mytexture)  

Notes:  
You can also use height = mytexture:height() instead of height = pge.texture.height(mytexture).  

# pge.texture.settarget()  
Set the texture object as a render target.  
  
boolean = pge.texture.settarget(texture)  

Parameters:  
texture – A texture object.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.texture.settarget(mytexture)  

Notes:  
You can also use mytexture:settarget() instead of pge.texture.settarget(mytexture). This function sets the texture as the ‘screen’ object so that any subsequent drawing etc. is done to this texture and not the screen. The texture MUST reside in VRAM (PGE_VRAM). Using pge.gfx.rendertoscreen() would return drawing to the screen. See the rendertarget sample for more details.  

# pge.texture.save()  
Save the texture object as a PNG file.  

pge.texture.save(texture, filename)  
  
Parameters:  
texture – A texture object.  
filename – The name of the output PNG file.  

Returns:  
None.  

Example:  
pge.texture.save(mytexture, “somefile.png”)  

Notes:  
You can also use mytexture:save(“somefile.png”) instead of pge.texture.save(mytexture, “somefile.png”).  

# pge.texture.toram()  
Move a texture from VRAM to RAM.  

boolean = pge.texture.toram(texture)  

Parameters:  
texture – A texture object.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.texture.toram(mytexture)  

Notes:  
You can also use result = mytexture:toram() instead of result = pge.texture.toram(mytexture).  

# pge.texture.tovram()  
Move a texture from RAM to VRAM.  

boolean = pge.texture.tovram(texture)  

Parameters:  
texture – A texture object.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.texture.tovram(mytexture)  

Notes:  
You can also use result = mytexture:tovram() instead of result = pge.texture.tovram(mytexture).  

# pge.texture.setmode()  
Set the mode for how all textures are applied.  

number = pge.texture.setmode(mode)  

Parameters:  
mode – One of PGE_TEX_MODE_MODULATE, PGE_TEX_MODE_DECAL, PGE_TEX_MODE_BLEND, PGE_TEX_MODE_REPLACE or PGE_TEX_MODE_ADD.  

Returns:  
The previous mode. One of PGE_TEX_MODE_MODULATE, PGE_TEX_MODE_DECAL, PGE_TEX_MODE_BLEND, PGE_TEX_MODE_REPLACE or PGE_TEX_MODE_ADD.  

Example:  
oldmode = pge.texture.setmode(PGE_TEX_MODE_MODULATE)  

Notes:  
The default mode is PGE_TEX_MODE_REPLACE.  

# pge.texture.swizzle()  
Swizzle a texture.  

boolean = pge.texture.swizzle(texture)  

Parameters:  
texture – A texture object.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.texture.swizzle(mytexture)  

Notes:  
Swizzling greatly improves drawing performance. When textures are loaded they are swizzled by default.  

# pge.texture.unswizzle()  
Unswizzle a texture.  

boolean = pge.texture.unswizzle(texture)  

Parameters:    
texture – A texture object.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.texture.unswizzle(mytexture)  

Notes:  
You may wish to unswizzle a texture so that you can access the pixel data for reading or writing.  

# pge.texture.pixel()  
Get or set a color value in a texture object.  

[object] = pge.texture.pixel(texture, x, y, [color])  

Parameters:  
texture – A texture object.  
x – The pixel position on the X axis.  
y – The pixel position on the Y axis.  
color – Optional argument. If set the pixel at x, y will be changed to this color value. If omitted the color value of the pixel at x, y will be returned.  

Returns:  
A color object representing the pixel at x, y if the color parameter is omitted.  

Example:  
mycolor = pge.texture.pixel(texture, 100, 20)  

Notes:  
Setting the color value of a pixel via this process is slow and should be avoided whenever possible. The function is provided for a ‘when needs must’ situation.  
