# pge.wav
***

References:  
samples/audio/wav.  

# pge.wav.load()  
Load a WAV file.  
object = pge.wav.load(filename)  

Parameters:  
filename – The name of the WAV file to load.  

Returns:  
nil if the WAV could not be loaded, otherwise the wav object.  

Example:  
mywav = pge.wav.load(“somefile.wav”)  

if not mywav then  
error(“Failed to load WAV.”)  
end  

Notes:  
None.  

# pge.wav.loadmemory()  
Load a WAV file from a memory stream.  

object = pge.wav.loadmemory(data)  

Parameters:  
data – The WAV data in memory.  

Returns:  
nil if the WAV could not be loaded, otherwise the wav object.  

Example:  
mywav = pge.wav.loadmemory(wavdata)  

if not mywav then  
error(“Failed to load WAV.”)  
end  

Notes:  
None.  

# pge.wav.play()  
Play a wav object.  

pge.wav.play(wav)  

Parameters:  
wav – A wav object.  

Returns:  
None.  

Example:  
pge.wav.play(mywav)  

Notes:  
You can also use mywav:play() instead of pge.wav.play(mywav).  

# pge.wav.stop()  
Stop playing a wav object.  

pge.wav.stop(wav)  

Parameters:  
wav – A previously loaded wav object.  

Returns:  
None.  

Example:  
pge.wav.stop(mywav)  

Notes:  
You can also use mywav:stop() instead of pge.wav.stop(mywav).  

# pge.wav.stopall()  
Stop playing all currently playing wav objects.  

pge.wav.stopall()  

Parameters:  
wav – A previously loaded wav object.  
  
Returns:  
None.  
  
Example:  
pge.wav.stopall()  

Notes:  
None.  

# pge.wav.isplaying()  
Check if a wav object is currently playing.  

boolean = pge.wav.isplaying(wav)  

Parameters:  
wav – A previously loaded wav object.  

Returns:  
true if the wav object is playing, otherwise false.  

Example:  
playing = pge.wav.isplaying(mywav)  

Notes:  
You can also use playing = mywav:isplaying() instead of playing = pge.wav.isplaying(mywav).  

# pge.wav.loop()  
Set if a wav object loops or not.  

pge.wav.loop(wav, [true|false])  

Parameters:  
wav – A previously loaded wav object.  
loop – Optional argument. Pass true to set the wav object looping or false to set it non looping. Omitting the parameter will toggle the previous setting.  

Returns:  
None.  

Example:  
pge.wav.loop(mywav, true)  

Notes:  
You can also use mywav:loop(true) instead of pge.wav.loop(mywav, true). The default is for looping to be false.  

# pge.wav.volume()  
Set the volume for a wav object.  
pge.wav.volume(wav, leftvolume, [rightvolume])  
  
Parameters:  
wav – A previously loaded wav object.  
leftvolume – Set the left volume.  
rightvolume – Optional argument. Set the right volume. If omitted, defaults to the same as the leftvolume parameter.  

Returns:  
None.  

Example:  
pge.wav.volume(mywav, 100, 50)  

Notes:  
You can also use mywav:volume(100, 50) instead of pge.wav.volume(mywav, 100, 50). The volume is passed as a percentage, 100 being full volume and 0 being no volume.  

# pge.wav.pitch()  
Set the pitch for a wav object.  
pge.wav.pitch(wav, pitch)  

Parameters:  
wav – A previously loaded wav object.  
pitch – The pitch.  

Returns:  
None.  

Example:  
pge.wav.pitch(mywav, 0.1)  

Notes:  
You can also use mywav:pitch(0.1) instead of pge.wav.pitch(mywav, 0.1).  

# pge.wav.data()  
Access the data of a wav object.  
string = pge.wav.data(wav)  

Parameters:  
wav – A previously loaded wav object.  
Returns:  
The raw audio data of the wav object as a string.  

Example:  
mywavdata = pge.wav.data(mywav)  

Notes:  
You can also use mywavdata = mywav:data() instead of mywavdata = pge.wav.data(mywav).  
