# pge.net
***

References:  
samples/net/download, samples/net/postform.  

# pge.net.init()  
Initialise net.  
boolean = pge.net.init()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.net.init()  
  
Notes:  
None.  

# pge.net.shutdown()  
Shutdown net.  

boolean = pge.net.shutdown()  

Parameters:  
None.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.net.shutdown()  

Notes:  
None.  

# pge.net.getfile()  
Download a file.  

boolean = pge.net.getfile(url, filename)  

Parameters:  
url – URL of the file to download.  
filename – Name to save the file as.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.net.getfile(“http://www.luaplayer.org/wlan-test.txt”, “wlan-test.txt”)  

Notes:  
See the sample in samples/net/download for further information.  

# pge.net.postform()  
Post data to a PHP page.  

boolean, string = pge.net.postform(url, data, [responsesize])  

Parameters:  
url – URL of the page to post to.  
data – The data to post.  
responsesize – Optional argument. The maximum size of the response.  

Returns:  
A boolean representing success and the response as a string or nil if no response.  

Example:  
result, responsetext = pge.net.postform(“http://pge.luaplayer.org/postform/postform.php”, “version=2&username=somename&score=132″, 4096)  

Notes:  
See the sample in samples/net/postform for further information.  

# pge.net.switchstatus()  
Get the status on the wifi switch.  

boolean = pge.net.switchstatus()  

Parameters:  
None.
  
Returns:  
true if the wifi switch is up (ie. active), otherwise false.  

Example:  
result = pge.net.switchstatus()  

Notes:  
None.  

# pge.net.disconnect()  
Disconnect from the access point.  

pge.net.disconnect()  

Parameters:  
None.  

Returns:  
None.    

Example:  
pge.net.disconnect()  

Notes:  
Initial connection should be made by using pge.utils.netinit() and pge.utils.netupdate().  

# pge.net.isconnected()  
Get the connected state of the wifi.  

boolean = pge.net.isconnected()  

Parameters:  
None.  

Returns:  
true if connected to wifi, otherwise false.  
  
Example:  
result = pge.net.isconnected()  

Notes:  
None.  

# pge.net.localip()  
Get the local IP address the PSP is connected to.  

string = pge.net.localip()  

Parameters:  
None.  

Returns:  
The IP address as a string on success, otherwise nil.  

Example:  
ipaddress = pge.net.localip()  

Notes:  
None.  

# pge.net.resolve()  
Resolve a hostname to an IP address.  

string = pge.net.resolve(hostname)  

Parameters:  
hostname – The hostname.  

Returns:  
The IP address as a string on success, otherwise nil.  

Example:  
ipaddress = pge.net.resolve(“www.luaplayer.org”)  

Notes:  
None.  

# pge.net.socket.create()  
Create a socket.  

object = pge.net.socket.create()  

Parameters:  
None.  

Returns:  
A socket object.  

Example:  
mysocket = pge.net.socket.create()  

Notes:  
None.  

# pge.net.socket.accept()  
Accept a connection on a socket.  

object = pge.net.socket.accept(socket)  

Parameters:  
socket – A socket object.  

Returns:  
A new socket object for the incoming connection.  

Example:  
newsocket = pge.net.socket.accept(mysocket)  

Notes:  
You can also use newsocket = mysocket:accept() instead of newsocket = pge.net.socket.accept(mysocket).  

# pge.net.socket.bind()  
Bind a socket to a port.  

boolean = pge.net.socket.bind(socket, port)  

Parameters:  
socket – A socket object.  
port – The port to bind on.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.net.socket.bind(mysocket, 5555)  

Notes:  
You can also use result = mysocket:bind(5555) instead of result = pge.net.socket.bind(mysocket, 5555).  

# pge.net.socket.listen()  
Listen for connections.  

boolean = pge.net.socket.listen(socket, maximum)  

Parameters:  
socket – A socket object.  
maximum – Maximum incoming connections to listen for.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.net.socket.listen(mysocket, 1)  

Notes:  
You can also use result = mysocket:listen(1) instead of result = pge.net.socket.listen(mysocket, 1).  

# pge.net.socket.connect()  
Connect to an IP and port.  

boolean = pge.net.socket.connect(socket, ip, port)  

Parameters:  
socket – A socket object.    
ip – The IP to connect to.  
port – The port to connect to.  

Returns:  
true on success, otherwise false.  

Example:  
result = pge.net.socket.connect(mysocket, “192.168.2.2″, 5555)  

Notes:  
You can also use result = mysocket:connect( “192.168.2.2″, 5555) instead of result = pge.net.socket.connect(mysocket, “192.168.2.2″, 5555).  

# pge.net.socket.send()  
Send data to a socket.  

number = pge.net.socket.send(socket, data)  

Parameters:  
socket – A socket object.  
data – The data to send.  

Returns:  
The number of bytes sent, -1 on error.  

Example:  
result = pge.net.socket.send(mysocket, somedata)  

Notes:  
You can also use result = mysocket:send(somedata) instead of result = pge.net.socket.send(mysocket, somedata).  

# pge.net.socket.receive()  
Receive data from a socket.  

string = pge.net.socket.receive(socket, [size])  

Parameters:  
socket – A socket object.  
size – Optional argument. Set how many bytes to receive. If omitted, defaults to 256.  

Returns:  
The data received.  

Example:  
data = pge.net.socket.receive(mysocket)  

Notes:  
You can also use data = mysocket:receive() instead of data = pge.net.socket.receive(mysocket).  

# pge.net.socket.close()  
Close a socket.  
pge.net.socket.close(socket)  

Parameters:  
socket – A socket object.  
Returns:    
None.  

Example:  
pge.net.close(mysocket)  

Notes:  
You can also use mysocket:close() instead of pge.net.socket.close(mysocket).  

# pge.net.socketset.create()  
Create a socket set.  
object = pge.net.socketset.create()  

Parameters:  
None.  
Returns:    
A socket set object.  

Example:  
mysocketset = pge.net.socketset.create()  

Notes:  
None.  

# pge.net.socketset.add()  
Add a socket to a socket set.  
pge.net.socketset.add(socketset, socket)  

Parameters:  
socketset – A socket set object.  
socket – A socket object.  

Returns:  
None.  

Example:  
pge.net.socketset.add(mysocketset, mysocket)  

Notes:  
You can also use mysocketset:add(mysocket) instead of pge.net.socketset.add(mysocketset, mysocket).  

# pge.net.socketset.clear()  
Clear a socket set.    
pge.net.socketset.clear(socketset)  

Parameters:  
socketset – A socket set object.  
Returns:  
None.  

Example:  
pge.net.clear(mysocketset)  

Notes:  
You can also use mysocketset:clear() instead of pge.net.socketset.clear(mysocketset).  

# pge.net.socketset.remove()  
Remove a socket from a socket set.  
pge.net.socketset.remove(socketset, socket)  

Parameters:  
socketset – A socket set object.  
socket – A socket object.  
Returns:  
None.  

Example:  
pge.net.socketset.remove(mysocketset, mysocket)  

Notes:  
You can also use mysocketset:remove(mysocket) instead of pge.net.socketset.remove(mysocketset, mysocket).  

# pge.net.socketset.ismember()  
Check if a socket is a member of a socket set.  
boolean pge.net.socketset.ismember(socketset, socket)  

Parameters:  
socketset – A socket set object.  
socket – A socket object.  
  
Returns:  
true if the socket is part of the socket set, otherwise false.  

Example:  
result = pge.net.socketset.ismember(mysocketset, mysocket)  

Notes:  
You can also use result = mysocketset:ismember(mysocket) instead of result = pge.net.socketset.ismember(mysocketset, mysocket).  

# pge.net.socketset.select()  
Check if any sockets are ready for reading.  
number = pge.net.socketset.select(socketset)  

Parameters:  
socketset – A socket set object.  
Returns:  
The number of sockets.  

Example:  
result = pge.net.socketset.select(mysocketset)  

Notes:  
You can also use result = mysocketset:select() instead of result = pge.net.socketset.select(mysocketset).  
