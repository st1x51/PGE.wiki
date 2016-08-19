# pge.zip
***
References:  
samples/zip.  

# pge.zip.open()  
Open a ZIP file.  
object = pge.zip.open(filename)  

Parameters:  
filepath – The path to the ZIP file to load.  

Returns:  
nil if the ZIP could not be loaded, otherwise the zip object.  

Example:  
myzip = pge.zip.open(“somefile.zip”)  

if not myzip then  
error(“Failed to open zip.”)  
end  

Notes:  
None.  

# pge.zip.close()  
Close a zip object.  

boolean = pge.zip.close(zip)  

Parameters:  
zip – The zip object.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.zip.close(myzip)  

Notes:  
You can also use myzip:close() instead of pge.zip.close(myzip).  

# pge.zip.read()  
Read a file from within a zip object.  

object = pge.zip.read(zip, filename, [password])  

Parameters:  
zip – The zip object.  
filename – The name of the file in the zip object.  
password – Optional argument. The password of the zip file.  

Returns:  
The zipfile object on success, otherwise nil.  

Example:  
fileinzip = pge.zip.read(myzip, “somefile.txt”, “pa55w0rd”)  

if not fileinzip then  
error(“Failed to read file in zip.”)  
end  

Notes:  
You can also use fileinzip = myzip:read(“somefile.txt”, “pa55w0rd”) instead of fileinzip = pge.zip.read(myzip, “somefile.txt”, “pa55w0rd”).  

# pge.zip.extract()  
Extract all files from a zip object.  

boolean = pge.zip.extract(zip, [password])  

Parameters:  
zip – The zip object.  
password – Optional argument. The password of the zip file.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.zip.extract(myzip, “pa55w0rd”)  

Notes:  
You can also use myzip:extract(“pa55w0rd”) instead of pge.zip.extract(myzip, “pa55w0rd”).  

# pge.zip.data()  
Access the data from a zipfile object.  

string = pge.zip.data(zipfile)  

Parameters:  
zipfile – A zipfile object.  

Returns:  
The data as a string.  

Example:  
fileinzipdata = pge.zip.data(fileinzip)  

Notes:  
You can also use fileinzipdata = fileinzip:data() instead of fileinzipdata = pge.zip.data(fileinzip).  

# pge.zip.size()  
Get the size of the data from a zipfile object.  

number = pge.zip.size(zipfile)  

Parameters:  
zipfile – A zipfile object.  

Returns:  
The size of the data in a zipfile object as a number.  

Example:  
fileinzipsize = pge.zip.size(fileinzip)  

Notes:  
You can also use fileinzipsize = fileinzip:size() instead of fileinzipsize = pge.zip.size(fileinzip).  
