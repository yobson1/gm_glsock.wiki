# Creating a socket

## GLSock
GLSock **GLSock**(number _type_)

### Parameters
_type_  
The type of socket to create, the following constants are accepted:  
`GLSOCK_TYPE_ACCEPTOR`  
`GLSOCK_TYPE_TCP`  
`GLSOCK_TYPE_UDP`  

### Description  
Creates a new socket.    

# Using a socket

The following are all meta functions of the GLSock object and therefore take a GLSock as it's first argument.  

## GLSock.Bind  
bool **GLSock.Bind**(string _host_, number _port_, function _callback_(GLSock _handle_, number _errno_))  

### Description
Binds the socket to the specific host and port.  
The host has to be a IP, it will not resolve.  

## GLSock.Listen
bool **GLSock.Listen**(number _backlog_, function _callback_(GLSock _handle_, number _errno_))

### Description
Sets the socket to listen mode, only works on sockets of type ACCEPTOR.  

## GLSock.Accept
bool **GLSock.Accept**(function _callback_(GLSock _handle_, GLSock _clientHandle_, number _errno_))

### Description
Accepts an incoming connection. When the connection is established the callback will be called. To accept another connection call this function again in the callback.  
Only works on sockets of type ACCEPTOR.

## GLSock.Connect
bool **GLSock.Connect**(string _host_, number _port_, function _callback_(GLSock _handle_, number _errno_))

### Parameters
_host_ Can be either an IP or hostname, it will be resolved.

### Description
Makes a connection to the host.  
Only works for sockets of type TCP.

## GLSock.Send
bool **GLSock.Send**(GLSockBuffer _buffer_, function _callback_(GLSock _handle_, number _bytesSent_, number _errno_))

### Parameters
_callback_  
Called whenever data is sent, this can be several times per Connect call as the data isn't always sent all at once.

### Description
Sends the data contained in buffer object to the endpoint.    
Only works on sockets of type TCP, for UDP see SendTo.

## GLSock.SendTo
bool **GLSock.SendTo**(GLSockBuffer _buffer_, string _host_, number _port_, function _callback(GLSock _handle_, number _bytesSent_, number _errno_))

### Parameters
_host_ Can be either an IP or hostname, it will be resolved.

### Description
Only works on sockets of type UDP, for TCP see Send.  

## GLSock.Read
bool **GLSock.Read**(number _bytesToRead_, function _callback_(GLSock _handle_, _GLSockBuffer _buffer_, number _errno_))

### Description
Only works on sockets of type TCP, for UDP see ReadFrom.  

## GLSock.ReadUntil
bool **GLSock.ReadUntil**(string _delimiter_, function _callback_(GLSock _handle_, _GLSockBuffer _buffer_, number _errno_))

### Description
Reads until the internal buffer holds delimiter and calls the callback.  
Only works on sockets of type TCP, for UDP see ReadFrom.  

## GLSock.Resolve
bool **GLSock.Resolve**(string _hostname_)

### Description
Not yet implemented.

## GLSock.Cancel
bool **GLSock.Cancel**()

### Description
Cancels all pending async operations.  
Any awaiting callbacks will be called with error `GLSOCK_ERROR_OPERATIONABORTED`.  

## GLSock.Close
bool **GLSock.Close**()

### Description
Closes the socket.  
Call Cancel before calling this to avoid crashes.  

## GLSock.Destroy
void **GLSock.Destroy**()

### Description
Closes the socket and destroys it on the next polling.  
The handle will be no longer valid.  

## GLSock.RemoteAddress
string **GLSock.RemoteAddress**()

### Description
Returns the IPv4 address of the remote endpoint when available.  

## GLSock.RemotePort
number **GLSock.RemotePort**()

### Description
Returns the port address of the remote endpoint when available.  

# Error Codes
`GLSOCK_ERROR_ACCESSDENIED`  
`GLSOCK_ERROR_ADDRESSFAMILYNOTSUPPORTED`  
`GLSOCK_ERROR_ADDRESSINUSE`  
`GLSOCK_ERROR_ALREADYCONNECTED`  
`GLSOCK_ERROR_ALREADYSTARTED`  
`GLSOCK_ERROR_BROKENPIPE`  
`GLSOCK_ERROR_CONNECTIONABORTED`  
`GLSOCK_ERROR_CONNECTIONREFUSED`  
`GLSOCK_ERROR_CONNECTIONRESET`  
`GLSOCK_ERROR_BADDESCRIPTOR`  
`GLSOCK_ERROR_BADADDRESS`  
`GLSOCK_ERROR_HOSTUNREACHABLE`  
`GLSOCK_ERROR_INPROGRESS`  
`GLSOCK_ERROR_INTERRUPTED`  
`GLSOCK_ERROR_INVALIDARGUMENT`  
`GLSOCK_ERROR_MESSAGESIZE`  
`GLSOCK_ERROR_NAMETOOLONG`  
`GLSOCK_ERROR_NETWORKDOWN`  
`GLSOCK_ERROR_NETWORKRESET`  
`GLSOCK_ERROR_NETWORKUNREACHABLE`  
`GLSOCK_ERROR_NODESCRIPTORS`  
`GLSOCK_ERROR_NOBUFFERSPACE`  
`GLSOCK_ERROR_NOMEMORY`  
`GLSOCK_ERROR_NOPERMISSION`  
`GLSOCK_ERROR_NOPROTOCOLOPTION`  
`GLSOCK_ERROR_NOTCONNECTED`  
`GLSOCK_ERROR_NOTSOCKET`  
`GLSOCK_ERROR_OPERATIONABORTED`  
`GLSOCK_ERROR_OPERATIONNOTSUPPORTED`  
`GLSOCK_ERROR_SHUTDOWN`  
`GLSOCK_ERROR_TIMEDOUT`  
`GLSOCK_ERROR_TRYAGAIN`  
`GLSOCK_ERROR_WOULDBLOCK`  