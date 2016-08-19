# pge.mp3
***


References:  
samples/audio/mp3.  

# pge.mp3.play()  
Play an MP3 file.  
boolean = pge.mp3.play(filename)  
  
Parameters:  
filename – The name of the MP3 file to play.  

Returns:  
true on success otherwise false.  

Example:  
result = pge.mp3.play(“somefile.mp3″)  

Notes:  
None.  

# pge.mp3.playmemory()  
Play an MP3 file from a memory stream.  

boolean = pge.mp3.play(data)  

Parameters:  
data – The MP3 file in memory.  

Returns:  
true on success otherwise false.  
  
Example:  
result = pge.mp3.playmemory(mp3data)  

Notes:  
None.  

# pge.mp3.stop()  
Stop playing an MP3 file.  

pge.mp3.stop()  

Parameters:  
None.  

Returns:  
None.  

Example:  
pge.mp3.stop()  

Notes:  
None.  

# pge.mp3.pause()  
Pause a playing MP3 file.  
  
pge.mp3.pause()  

Parameters:  
None.  

Returns:  
None.  

Example:  
pge.mp3.pause()  

Notes:  
The first time this function is called the playing MP3 file is paused. The next time it is called the MP3 is unpaused. This process repeats for subsequent calls to pge.mp3.pause()  

# pge.mp3.loop()  
Set whether the MP3 should loop or not.  

pge.mp3.loop(true|false)  

Parameters:  
Pass true to set the MP3 to loop, pass false to not loop.  

Returns:  
None.  

Example:  
pge.mp3.loop(true)  

Notes:  
None.  

# pge.mp3.volume()  
Set the volume of MP3 playback.  

number = pge.mp3.volume(volume)  

Parameters:  
volume – The new volume (between 0 and 100000).  

Returns:  
The actual new volume.  

Example:  
newvolume = pge.mp3.volume(50000)  

Notes:  
The default volume is 32678.  

# pge.mp3.isplaying()  
Returns whether an MP3 file is playing or not.  

boolean = pge.mp3.isplaying()  

Parameters:  
None.  

Returns:  
true if an MP3 is being played otherwise false.  

Example:  
playing = pge.mp3.isplaying()  

Notes:  
None.  

# pge.mp3.getaudiodata()  
Get the raw audio data from the playing MP3.  

number = pge.mp3.getaudiodata(position)  

Parameters:  
position – Position within the read buffer to get the data from.  

Returns:  
The raw audio data from the MP3 read buffer at the position specified.  

Example:  
audiodata = pge.mp3.getaudiodata(320)  

Notes:  
None.  

# pge.mp3.getinfo()  
Get ID3 tag information from the currently playing MP3 file.  

object = pge.mp3.getinfo()  

Parameters:  
None.  

Returns:  
An mp3info object on success, otherwise nil.  

Example:  
mp3info = pge.mp3.getinfo()  

Notes:  
None.  

# pge.mp3.title()  
Get the ID3 title tag information from an mp3info object.  

string = pge.mp3.title(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The title as a string. If the ID3 title tag is not present a blank string is returned.  

Example:  
mp3title = pge.mp3.title(mp3info)  

Notes:  
You can also use mp3title = mp3info:title() instead of mp3title = pge.mp3.title(mp3info).  

# pge.mp3.artist()  
Get the ID3 artist tag information from an mp3info object.  

string = pge.mp3.artist(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The artist as a string. If the ID3 artist tag is not present a blank string is returned.  

Example:  
artist = pge.mp3.artist(mp3info)  

Notes:  
You can also use artist = mp3info:artist() instead of artist = pge.mp3.artist(mp3info).  

# pge.mp3.album()  
Get the ID3 album tag information from an mp3info object.  

string = pge.mp3.album(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The album as a string. If the ID3 album tag is not present a blank string is returned.  

Example:  
album = pge.mp3.album(mp3info)  

Notes:  
You can also use album = mp3info:album() instead of album = pge.mp3.album(mp3info).  

# pge.mp3.year()  
Get the ID3 year tag information from an mp3info object.  

string = pge.mp3.year(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The year as a string. If the ID3 year tag is not present a blank string is returned.  

Example:  
year = pge.mp3.year(mp3info)  

Notes:  
You can also use year = mp3info:year() instead of year = pge.mp3.year(mp3info).  

# pge.mp3.comment()  
Get the ID3 comment tag information from an mp3info object.  
  
string = pge.mp3.comment(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The comment as a string. If the ID3 comment tag is not present a blank string is returned.  

Example:  
comment = pge.mp3.comment(mp3info)  

Notes:  
You can also use comment = mp3info:comment() instead of comment = pge.mp3.comment(mp3info).  

# pge.mp3.genrecode()  
Get the ID3 genre code tag information from an mp3info object.  

string = pge.mp3.genrecode(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The genre code as a string. If the ID3 genre code tag is not present a blank string is returned.  

Example:  
genrecode = pge.mp3.genrecode(mp3info)  

Notes:  
You can also use genrecode = mp3info:genrecode() instead of genrecode = pge.mp3.genrecode(mp3info).  

# pge.mp3.genre()  
Get the ID3 genre tag information from an mp3info object.  

string = pge.mp3.genre(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The genre as a string. If the ID3 genre tag is not present a blank string is returned.  

Example:    
genre = pge.mp3.genre(mp3info)  

Notes:  
You can also use genre = mp3info:genre() instead of genre = pge.mp3.genre(mp3info).  

# pge.mp3.id3version()  
Get the ID3 tag version from an mp3info object.  

string = pge.mp3.id3version(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The ID3 version as a string. If the ID3 version is not present a blank string is returned.  

Example:  
id3 = pge.mp3.id3version(mp3info)  

Notes:  
You can also use id3 = mp3info:id3version() instead of id3 = pge.mp3.id3version(mp3info).  

# pge.mp3.track()  
Get the ID3 track tag information from an mp3info object.  

number = pge.mp3.track(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The track as a number. If the ID3 track tag is not present 0 is returned.  

Example:  
track = pge.mp3.track(mp3info)  

Notes:  
You can also use track = mp3info:track() instead of track = pge.mp3.track(mp3info).  

# pge.mp3.tracktext()  
Get the ID3 track tag information (as text) from an mp3info object.  

string = pge.mp3.tracktext(mp3info)  
  
Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The track as a string. If the ID3 track tag is not present a blank string is returned.  

Example:  
tracktext = pge.mp3.tracktext(mp3info)  

Notes:  
You can also use tracktext = mp3info:tracktext() instead of tracktext = pge.mp3.tracktext(mp3info).  

# pge.mp3.picoffset()  
Get the ID3 picture offset tag information from an mp3info object.  

number = pge.mp3.picoffset(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The picture offset as a number. If the ID3 picture offset tag is not present 0 is returned.  

Example:  
picoffset = pge.mp3.picoffset(mp3info)  

Notes:  
You can also use picoffset = mp3info:picoffset() instead of picoffset = pge.mp3.picoffset(mp3info).  

# pge.mp3.piclength()  
Get the ID3 picture length tag information from an mp3info object.  

number = pge.mp3.piclength(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The picture length as a number. If the ID3 picture length tag is not present a blank string is returned.  

Example:  
piclength = pge.mp3.piclength(mp3info)  

Notes:  
You can also use piclength = mp3info:piclength() instead of piclength = pge.mp3.piclength(mp3info).  

# pge.mp3.length()  
Get the ID3 length tag information from an mp3info object.  

number = pge.mp3.length(mp3info)  

Parameters:  
mp3info – An mp3info object returned from pge.mp3.getinfo()  

Returns:  
The length as a number. If the ID3 length tag is not present a blank string is returned.  

Example:  
length = pge.mp3.length(mp3info)  

Notes:  
You can also use length = mp3info:length() instead of length = pge.mp3.length(mp3info)  
