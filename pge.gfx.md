# pge.gfx
***


References:  
samples/graphics/shapes.  

# pge.gfx.startdrawing()  
Start drawing.  
pge.gfx.startdrawing()  

Parameters:  
None.  

Returns:  
None.  

Example:  
pge.gfx.startdrawing()  

Notes:  
Must be called before any drawing using pge.gfx, pge.font or pge.texture is done.  

# pge.gfx.enddrawing()  
End drawing.  

pge.gfx.enddrawing()  

Parameters:  
None.  

Returns:  
None.  

Example:  
pge.gfx.enddrawing()  

Notes:  
None.  

# pge.gfx.swapbuffers()  
Swap the buffers (displaying the current buffer that was drawn to).  

pge.gfx.swapbuffers([vsync])  

Parameters:  
vsync – Optional argument. A boolean representing whether to wait for vsync or not. Defaults to true if omitted.  

Returns:  
None.  

Example:  
pge.gfx.swapbuffers(true)  

Notes:  
The normal game loop would call pge.gfx.startdrawing(), do any drawing needed then call pge.gfx.enddrawing() and pge.gfx.swapbuffers().  

# pge.gfx.createcolor()  
Create a color object.  

object = pge.gfx.createcolor(r, g, b, [a])  

Parameters:  
r – The red value between 0 – 255.  
g – The green value between 0 – 255.  
b – The blue value between 0 – 255.  
a – Optional argument. The alpha value between 0 – 255. Defaults to 255 if omitted.  

Returns:  
The color object.  

Example:  
white = pge.gfx.createcolor(255, 255, 255)  

Notes:  
None.  

# pge.gfx.red()  
Set/get the red value of a color object.  

[number] = pge.gfx.red(color, [value])  

Parameters:  
color – A color object.  
value – Optional argument. If set will alter the red value of the color to the value given.  

Returns:  
The red value of the color if value is omitted, or nothing if value is passed.  

Example:  
redvalue = pge.gfx.red(white)  
pge.gfx.red(white, redvalue + 1)  

Notes:  
None.  

# pge.gfx.green()  
Set/get the green value of a color object.  

[number] = pge.gfx.green(color, [value])  

Parameters:  
color – A color object.  
value – Optional argument. If set will alter the green value of the color to the value given.  

Returns:  
The green value of the color if value is omitted, or nothing if value is passed.  

Example:  
greenvalue = pge.gfx.green(white)  
pge.gfx.green(white, greenvalue + 1)  
Notes:  
None.  

# pge.gfx.blue()  
Set/get the blue value of a color object.  
  
[number] = pge.gfx.blue(color, [value])  

Parameters:  
color – A color object.  
value – Optional argument. If set will alter the blue value of the color to the value given.  

Returns:  
The blue of the color if value is omitted, or nothing if value is passed.  
  
Example:  
bluevalue = pge.gfx.blue(white)  
pge.gfx.blue(white, bluevalue + 1)  
Notes:  
None.  

# pge.gfx.alpha()  
Set/get the alpha value of a color object.  

[number] = pge.gfx.alpha(color, [value])  

Parameters:  
color – A color object.  
value – Optional argument. If set will alter the alpha value of the color to the value given.  

Returns:  
The alpha value of the color if value is omitted, or nothing if value is passed.  

Example:  
alphavalue = pge.gfx.alpha(white)  
pge.gfx.alpha(white, alphavalue + 1)  
Notes:  
None.  

# pge.gfx.clearscreen()  
Clear the screen to a color.  

pge.gfx.clearscreen([color])  

Parameters:  
color – Optional argument. A color object. If omitted defaults to black.  

Returns:  
None.  

Example:  
white = pge.gfx.createcolor(255, 255, 255)  
pge.gfx.clearscreen(white)  

Notes:  
None.  

# pge.gfx.rendertoscreen()  
Set the render target to the screen.  

pge.gfx.rendertoscreen()  

Parameters:  
None.  

Returns:  
None.  
  
Example:  
pge.gfx.rendertoscreen()  
  
Notes:  
Rendering defaults to the screen on initialisation. This functions is used to return rendering to the screen after pge.texture.settarget() has been used.  

# pge.gfx.drawline()  
Draw a line.  

pge.gfx.drawline(startx, starty, endx, endy, color)  

Parameters:  
startx – The starting X position.  
starty – The starting Y position.  
endx – The end X position.  
endy – The end Y position.  
color – A color object.  

Returns:  
None.  

Example:  
pge.gfx.drawline(0, 0, 480, 272, white)  

Notes:  
None.  

# pge.gfx.drawstar()  
Draw a star.  

pge.gfx.drawstar(x, y, outerradius, innerradius, numpoints, color, [rotation])  

Parameters:  
x – The X position of the center of the star.  
y – The Y position of the center of the star.  
outterradius – The outer radius.  
innerradius – The inner radius.  
numpoints – The number of points to draw. Higher values give better quality but take longer to draw.  
color – A color object.  
rotation – Optional argument. Rotation in radians.  

Returns:  
None.  

Example:  
pge.gfx.drawstar(300, 100, 19, 50, 5, white, 1)  

Notes:  
None.  
  
# pge.gfx.drawstaroutline()  
Draw an outline of a star.  

pge.gfx.drawstaroutline(x, y, outerradius, innerradius, numpoints, color, [rotation])  

Parameters:  
x – The X position of the center of the star.  
y – The Y position of the center of the star.  
outterradius – The outer radius.  
innerradius – The inner radius.  
numpoints – The number of points to draw. Higher values give better quality but take longer to draw.  
color – A color object.  
rotation – Optional argument. Rotation in radians.  

Returns:  
None.  

Example:  
pge.gfx.drawstaroutline(300, 100, 19, 50, 5, white, 1.23)  

Notes:  
None.  

# pge.gfx.drawcircle()  
Draw a circle.  

pge.gfx.drawcircle(x, y, radius, numsteps, color)  

Parameters:  
x – The X position of the center of the circle.  
y – The Y position of the center of the circle.  
radius – The radius of the circle.  
numsteps – Number of steps to take when drawing the circle. Larger values create better looking circles but take longer.  
color – A color object.  

Returns:  
None.  

Example:  
pge.gfx.drawcircle(50, 50, 50, 30, white)  

Notes:  
None.  

# pge.gfx.drawcircleoutline()  
Draw an outline of a circle.  

pge.gfx.drawcircleoutline(x, y, radius, numsteps, color)  

Parameters:  
x – The X position of the center of the circle.  
y – The Y position of the center of the circle.  
radius – The radius of the circle.  
numsteps – Number of steps to take when drawing the circle. Larger values create better looking circles but take longer.  
color – A color object.  

Returns:  
None.  
  
Example:  
pge.gfx.drawcircleoutline(50, 50, 50, 30, white)  
  
Notes:  
None.  
  
# pge.gfx.drawrect()  
Draw a rectangle.  

pge.gfx.drawrect(x, y, width, height, color, [rotation])  

Parameters:  
x – The X position of the top left corner of the rectangle.  
y – The Y position of the top left corner of the rectangle.  
width – The width of the rectangle.  
height – The height of the rectangle.  
color – A color object.  
rotation – Optional argument. The rotation in radians.  

Returns:  
None.  

Example:  
pge.gfx.drawrect(50, 50, 50, 30, white, 1.23)  

Notes:  
None.  

# pge.gfx.drawrectoutline()  
Draw an outline of a rectangle.  

pge.gfx.drawrectoutline(x, y, width, height, color, [rotation])  

Parameters:  
x – The X position of the top left corner of the rectangle.  
y – The Y position of the top left corner of the rectangle.  
width – The width of the rectangle.  
height – The height of the rectangle.  
color – A color object.  
rotation – Optional argument. The rotation in radians.  

Returns:  
None.  

Example:    
pge.gfx.drawrectoutline(50, 50, 50, 30, white, 1.23)  

Notes:  
None.  

# pge.gfx.drawrectgrad()  
Draw a gradient rectangle.  

pge.gfx.drawrectgrad(x, y, width, height, color1, color2, color3, color4, [rotation])  

Parameters:  
x – The X position of the top left corner of the rectangle.  
y – The Y position of the top left corner of the rectangle.  
width – The width of the rectangle.  
height – The height of the rectangle.  
color1 – A color object for the top left corner of the rectangle.  
color2 – A color object for the bottom left corner of the rectangle.  
color3 – A color object for the bottom right corner of the rectangle.  
color4 – A color object for the top right corner of the rectangle.  
rotation – Optional argument. The rotation in radians.  

Returns:  
None.  

Example:  
pge.gfx.drawrectgrad(50, 50, 50, 30, white, blue, green, red, 1.23)  

Notes:  
None.  

# pge.gfx.drawcustom()  
Draw a custom vertex table.  

pge.gfx.drawcustom(primitive, type, vertices)  

Parameters:  
primitive – One of PGE_PRIM_POINTS, PGE_PRIM_LINES, PGE_PRIM_LINE_STRIP, PGE_PRIM_TRIANGLES, PGE_PRIM_TRIANGLE_STRIP, PGE_PRIM_TRIANGLE_FAN or PGE_PRIM_SPRITES.
type – One of PGE_VERT_V, PGE_VERT_NV, PGE_VERT_CV, PGE_VERT_CNV, PGE_VERT_TV, PGE_VERT_TNV, PGE_VERT_TCV or PGE_VERT_TCNV.  
vertices – A table containing the vertices.  

Returns:  
None.  

Example:  
pge.gfx.drawcustom(PGE_PRIM_TRIANGLES, PGE_VERT_V, verticestable)  

Notes:  
See the sample in samples/audio/mp3 for further information.  

# pge.gfx.setblendmode()  
Set how blending is performed.  

number = pge.gfx.setblendmode(mode)  

Parameters:  
mode – Either PGE_BLEND_MODE_REGULAR or PGE_BLEND_MODE_TRANSPARENT.  

Returns:  
The previous blend mode.  

Example:  
oldblendmode = pge.gfx.setblendmode(PGE_BLEND_MODE_TRANSPARENT)  

Notes:    
The default on initialisation is PGE_BLEND_MODE_REGULAR.  

# pge.gfx.screenshot()  
Take a screenshot.  

pge.gfx.screenshot(filename)  

Parameters:  
filename – The path to save the screenshot.  

Returns:  
None.  

Example:  
pge.gfx.screenshot(“screenshot1.png”)  

Notes:  
None.  
