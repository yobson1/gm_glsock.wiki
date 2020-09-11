# Creating a buffer

## GLSockBuffer
GLSockBuffer **GLSockBuffer**()

### Description
Creates a new buffer.  

# Using a buffer

The following are all meta functions of the GLSockBuffer object and therefore take a GLSockBuffer as it's first argument.  
All write functions return the number of bytes written, or nil if something went wrong.  
All read functions read the requested data and the number of bytes read, or nil if something went wrong.  

## GLSockBuffer.Write
number **GLSockBuffer.Write**(string _data_)  

### Description
Writes data into the current buffer position.  
Returns the number of bytes written.

## GLSockBuffer.Read
string, number **GLSockBuffer.Read**(number _byteCount_)  

### Description
Reads the given number of bytes, if there is not enough data it will return as much as it can.  
Returns the data and the number of bytes read.  

## GLSockBuffer.WriteString
number **GLSockBuffer.WriteString**(string _string_)

### Description
Writes a null terminated string to the buffer.  

## GLSockBuffer.ReadString
string, number **GLSockBuffer.ReadString**()

### Description
Reads a null terminated string from the buffer.

## GLSockBuffer.WriteDouble
number **GLSockBuffer.WriteDouble**(number _double_, [bool _swapEndian_])

### Description
Writes a 64 bit double precision floating point number to the buffer.

## GLSockBuffer.ReadDouble
number, number **GLSockBuffer.ReadDouble**([bool _swapEndian_])

### Description
Reads a 64 bit double precision floating point number from the buffer.

## GLSockBuffer.WriteFloat
number **GLSockBuffer.WriteFloat**(number _float_, [bool _swapEndian_])

### Description
Writes a 32 bit single precision floating point number to the buffer.

## GLSockBuffer.ReadFloat
number, number **GLSockBuffer.ReadFloat**([bool _swapEndian_])

### Description
Reads a 32 bit single precision floating point number from the buffer.

## GLSockBuffer.WriteLong
number **GLSockBuffer.WriteLong**(number _long_, [bool _swapEndian_])

### Description
Writes a signed 64 bit long to the buffer.

## GLSockBuffer.ReadLong
number, number **GLSockBuffer.ReadLong**([bool _swapEndian_])

### Description
Reads a signed 64 bit long from the buffer.

## GLSockBuffer.WriteULong
number **GLSockBuffer.WriteULong**(number _long_, [bool _swapEndian_])

### Description
Writes an unsigned 64 bit long to the buffer.

## GLSockBuffer.ReadULong
number, number **GLSockBuffer.ReadULong**([bool _swapEndian_])

### Description
Reads an unsigned 64 bit long from the buffer.

## GLSockBuffer.WriteInt
number **GLSockBuffer.WriteInt**(number _int_, [bool _swapEndian_])

### Description
Writes a signed 32 bit int to the buffer.

## GLSockBuffer.ReadInt
number, number **GLSockBuffer.ReadInt**([bool _swapEndian_])

### Description
Reads a signed 32 bit int from the buffer.

## GLSockBuffer.WriteUInt
number **GLSockBuffer.WriteUInt**(number _int_, [bool _swapEndian_])

### Description
Writes an unsigned 32 bit int to the buffer.

## GLSockBuffer.ReadUInt
number, number **GLSockBuffer.ReadUInt**([bool _swapEndian_])

### Description
Reads an unsigned 32 bit int from the buffer.

## GLSockBuffer.WriteShort
number **GLSockBuffer.WriteShort**(number _short_, [bool _swapEndian_])

### Description
Writes a signed 16 bit short to the buffer.

## GLSockBuffer.ReadShort
number, number **GLSockBuffer.ReadShort**([bool _swapEndian_])

### Description
Reads a signed 16 bit short from the buffer.

## GLSockBuffer.WriteUShort
number **GLSockBuffer.WriteUShort**(number _short_, [bool _swapEndian_])

### Description
Writes an unsigned 16 bit short to the buffer.

## GLSockBuffer.ReadUShort
number, number **GLSockBuffer.ReadUShort**([bool _swapEndian_])

### Description
Reads an unsigned 16 bit short from the buffer.

## GLSockBuffer.WriteByte
number **GLSockBuffer.WriteByte**(number _byte_)

### Description
Writes a single unsigned byte to the buffer.

## GLSockBuffer.ReadByte
number, number **GLSockBuffer.ReadByte**()

### Description
Writes a single unsigned byte to the buffer.

## GLSockBuffer.WriteSByte
number **GLSockBuffer.WriteSByte**(number _byte_)

### Description
Writes a single signed byte to the buffer.

## GLSockBuffer.ReadSByte
number, number **GLSockBuffer.ReadSByte**()

### Description
Writes a single signed byte to the buffer.

## GLSockBuffer.WriteChar
number **GLSockBuffer.WriteChar**(string _char_)

### Parameters
_char_ Should be a string of length one. If it is any longer it will only use the first character anyway.  

### Description
Writes a single unsigned byte to the buffer.  

## GLSockBuffer.Size
number **GLSockBuffer.Size**()

### Description
Returns the current size of the buffer in bytes.  

## GLSockBuffer.Tell
number **GLSockBuffer.Tell**()

### Description
Returns the current position of the buffer.

## GLSockBuffer.Seek
bool **GLSockBuffer.Seek**(number _pos_, number _method_)

### Parameters
_method_ Accepts:  
`GLSOCKBUFFER_SEEK_SET`  
`GLSOCKBUFFER_SEEK_CUR`  
`GLSOCKBUFFER_SEEK_END`

### Description
Sets the current buffer position.

## GLSockBuffer.EOB
bool **GLSockBuffer.EOB**()

### Description
Returns if the buffer has reached the end or not.

## GLSockBuffer.Empty
bool **GLSockBuffer.Empty**()

### Description
Returns if the buffer is empty or not.

## GLSockBuffer.Clear
bool **GLSockBuffer.Clear**(number _count_, [number _position_ = 0]

### Description
Erases the content from position until position + count.
