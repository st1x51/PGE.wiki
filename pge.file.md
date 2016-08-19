# pge.file
***

References:  
samples/file.  

# pge.file.open()  
Open or create a file.  
object = pge.file.open(filename, flags)  

Parameters:  
filename – The file path to open or create.  
flags – One or more of PGE_FILE_RDONLY, PGE_FILE_WRONLY, PGE_FILE_RDWR, PGE_FILE_APPEND, PGE_FILE_CREATE, PGE_FILE_TRUNC or PGE_FILE_ALL.  

Returns:  
The file object on success, otherwise nil.  

Example:  
myfile = pge.file.open(“somefile.txt”, PGE_FILE_RDONLY)  

if not myfile then  
error(“Error opening file.”)  
end  

Notes:  
Works with absolute or relative paths.  

# pge.file.openasync()  
Open or create a file (asynchronous).  

object = pge.file.openasync(filename, flags)  

Parameters:  
filename – The file path to open or create.  
flags – One or more of PGE_FILE_RDONLY, PGE_FILE_WRONLY, PGE_FILE_RDWR, PGE_FILE_APPEND, PGE_FILE_CREATE, PGE_FILE_TRUNC or PGE_FILE_ALL.  

Returns:  
The file object on success, otherwise nil.  

Example:  
myfile = pge.file.openasync(“somefile.txt”, PGE_FILE_RDONLY)  

if not myfile then  
error(“Error opening file.”)  
end  

Notes:  
Works with absolute or relative paths.  

# pge.file.openmemory()  
Open a file for reading (in memory).  

object = pge.file.openmemory(data)  

Parameters:  
data – The file in memory.  

Returns:  
The file object on success, otherwise nil.  

Example:  
myfile = pge.file.openmemory(data)  

if not myfile then  
error(“Error opening file.”)  
end  

Notes:  
None.  

# pge.file.close()  
Close an opened file.  

pge.file.close(file)  

Parameters:  
file – A file object.  

Returns:  
None.  

Example:  
pge.file.close(myfile)  

Notes:  
You can also use myfile:close() instead of pge.file.close(myfile).  
 
# pge.file.seek()  
Seek through an opened file.  

number = pge.file.seek(file, offset, direction)  

Parameters:  
file – A file object.  
offset – The number of bytes to seek within the file.  
direction – One of PGE_FILE_SET (beginning of file), PGE_FILE_CUR (current position in file), PGE_FILE_END (end of file).  

Returns:  
The position within the file after the seek.  

Example:  
– Seek 10 bytes from the beginning of the file  
position = pge.file.seek(myfile, 10, PGE_FILE_SET)  

Notes:  
You can also use myfile:seek(offset, direction) instead of pge.file.seek(myfile, offset, direction).  

# pge.file.read()  
Read from an opened file.  

string = pge.file.read(file, size)  

Parameters:  
file – A file object.  
size – The amount to read, in bytes.  

Returns:  
The data read from the file, or nil if no data could be read.  

Example:  
– Read 10 bytes from the file  
data = pge.file.read(myfile, 10)  

Notes:  
You can also use data = myfile:read(size) instead of data = pge.file.read(myfile, size).  

# pge.file.readnum()  
Read a number from an opened file.  

number = pge.file:readnum(file)  

Parameters:  
file – A file object.  

Returns:  
The number read from the file, or nil if the number could not be read.  

Example:  
somenumber = pge.file.readnum(myfile)  

Notes:  
It’s not possible to check whether the value read from the file is actually a number or not. Internally the function just reads 4 bytes from the file and returns it as a number. You can also use somenumber = myfile:readnum() instead of somenumber = pge.file.readnum(myfile).  

# pge.file.write()  
Write to an opened file.  

number = pge.file.write(file, data)  
  
Parameters:  
file – A file object.  
data – The data to write. Can either be a number or a string.  

Returns:  
The number of bytes written.  

Example:  
written = pge.file.write(myfile, “Highscore = 4″)  

Notes:  
You can also use myfile:write(“Highscore = 4″) instead of pge.file.write(myfile, “Highscore = 4″).  

# pge.file.tell()  
Get the current position within an opened file.  

number = pge.file.tell(file)  

Parameters:  
file – A file object.  
 
Returns:  
The current position within the file.  

Example:  
position = pge.file.tell(myfile)  

Notes:  
You can also use myfile:tell() instead of pge.file.tell(myfile).  

# pge.file.rewind()  
Rewind to the beginning of an opened file.  

number = pge.file.rewind(file)  

Parameters:  
file – A file object.  
Returns:  
The current position within the file (should be 0 as we rewind to the beginning).  

Example:  
position = pge.file.rewind(myfile)  

Notes:  
You can also use myfile:rewind() instead of pge.file.rewind(myfile).  

# pge.file.size()  
Get the size of an opened file.  

number = pge.file.size(file)  

Parameters:  
file – A file object.  
Returns:  
The size of the file.  

Example:  
size = pge.file.size(myfile)  

Notes:  
You can also use myfile:size() instead of pge.file.size(myfile).  

# pge.file.remove()  
Remove (delete) a file.  

boolean = pge.file.remove(filename)  

Parameters:  
filename- Name of the file to remove.  
Returns:  
true on success, otherwise false.  

Example:  
result = pge.file.remove(“somefile.txt”)  

Notes:  
Works with absolute or relative paths.  

# pge.file.rename()  
Rename a file or directory.  

boolean = pge.file.rename(oldname, newname)  

Parameters:  
oldname – The current file name.  
newname – The new file name.  
Returns:  
true on success, otherwise false.  

Example:  
result = pge.file.rename(“somefile.txt”, “someotherfile.txt”)  

Notes:  
Works with absolute or relative paths.  

# pge.file.exists()  
Check if a file exists.  

boolean = pge.file.exists(filename)  

Parameters:  
filename – The path to the file.  

Returns:  
true if the file exists, otherwise false  

Example:  
result = pge.file.exists(“somefile.txt”)  

Notes:  
Works with absolute or relative paths. If filename is a directory and not a file the function will return false.  
