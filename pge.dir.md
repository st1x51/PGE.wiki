# pge.dir
***

References:  
samples/dir.  

# pge.dir.mkdir()  
Create a new directory.  
boolean = pge.dir.mkdir(name)  

Parameters:  
name – The name of the directory to create.  

Returns:  
true on success, else false. 

Example:  
result = pge.dir.mkdir(“newdir”)  

Notes:  
Works with absolute or relative paths.  
 
# pge.dir.rmdir()  
Remove a directory.  

boolean = pge.dir.rmdir(name) 

Parameters:  
name – The name of the directory to remove.  

Returns:  
true on success, else false 

Example:  
result = pge.dir.rmdir(“olddir”)  

Notes:  
Works with absolute or relative paths.  

# pge.dir.chdir()  
Change the current working directory.  

boolean = pge.dir.chdir(path) 

Parameters:  
path – The path to change to.  

Returns:  
true on success, else false.  

Example:  
result = pge.dir.chdir(“some/new/path”) 

Notes:  
Works with absolute or relative paths.  

# pge.dir.getcwd()  
Retrieve the current working directory.  

string = pge.dir.getcwd()  

Parameters:  
None.  

Returns:  
The current working directory.  

Example:  
cwd = pge.dir.getcwd()  

Notes:  
At launch the current working directory is set as the path the EBOOT was launched from. It is altered by using functions like pge.dir.chdir().  

# pge.dir.open()  
Open a directory for reading.  

object = pge.dir.open([path])  

Parameters:  
path – Optional argument. The directory path to open or if omitted will open the current working directory.  

Returns:  
The directory object on success otherwise nil.  

Example:  
mydir = pge.dir.open(“somedir”)  

if mydir then  
— Process the directory as needed  
end  

Notes:  
A directory needs to be opened using pge.dir.open() before the contents can be read using pge.dir.read().  

# pge.dir.close()  
Close a previously opened directory.  

pge.dir.close(dir)  

Parameters:  
dir – A directory object.  

Returns: 
None.  

Example:  
pge.dir.close(mydir)  

Notes:  
You can also use mydir:close() instead of pge.dir.close(mydir).  

# pge.dir.read()  
Read the contents of a previously opened directory.  

table = pge.dir.read(dir)  

Parameters:  
dir – A directory object.  

Returns:  
The contents of the directory as a table of tables. Use #table to get the number of entries. Each table entry has a string name, an integer size and a boolean value dir which signifies whether the entry is a file or a directory.  

Example:  
entries = pge.dir.read(mydir)  

for index, entry in entries do  
— Do something with the entry  
end  

Notes:  
You can also use entries = mydir:read() instead of entries = pge.dir.read(mydir).  

# pge.dir.exists()  
Check if a directory exists.  

boolean = pge.dir.exists(dirpath)  

Parameters:  
dirpath – The path to the directory.  

Returns:  
true if the directory exists, otherwise false  

Example:  
result = pge.dir.exists(“somedir”)  

Notes:  
Works with absolute or relative paths. If dirpath is a file and not a directory the function will return false.  
