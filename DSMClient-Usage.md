## Creating a DSMClient
Each Client that attaches to a DSMServer must have a unique client ID from 0 to 255.
### In C++

### In Python
To create a DSMClient with client ID Y and connect to the server with ID X
```python
import pydsm
client = pydsm.Client(X,Y)
```

## Registering buffers
### Local and Local only
#### In C++
#### In Python
To register a local buffer with name N and size X
```python
client.registerLocalBuffer(N,X,False)
```
To register a local only buffer with the same parameters
```python
client.registerLocalBuffer(N,X,True)
```
These functions return true on success and false on failure

### Remote
#### In C++
#### In Python
To register a remote buffer with name N, from a server with ID X at IP address Y
```python
client.registerRemoteBuffer(N,Y,X)
```

## Disconnecting from buffers
### Local and Local only
#### In C++
#### In Python
To disconnect from a local or local only buffer with name N
```python
client.disconnectFromLocalBuffer(N)
```
### Remote
#### In C++
#### In Python
To disconnect from a remote buffer with name N, server ID X, and IP address Y
```python
client.disconnectFromRemoteBuffer(N,Y,X)
```

## Checking for the existence of buffers
### Local and Local only
#### In C++
#### In Python
To check if a local or local only buffer exists with name N
```python
client.doesLocalExist(N)
```
### Remote
#### In C++
#### In Python
To check if a remote buffer exists with name N, server ID X, and IP address Y
```python
client.doesRemoteExist(N,Y,X)
```
Note: this checks if the remote buffer has already been registered and created, not whether the remote server has a buffer with name N

## Getting the contents of a buffer
### Local or local only
#### In C++
#### In Python
To get the contents of a local or local only buffer with name N
```python
data = client.getLocalBufferContents(N)
```
### Remote
#### In C++
#### In Python
To get the contents of a remote buffer with name N, server ID X, and IP address Y
```python
data = client.getRemoteBufferContents(N,Y,X)
```

## Setting the contents of a buffer
### Local or local only
#### In C++
#### In Python
To set the contents of a local or local only buffer with name N
```python
data = "sample text"
client.setLocalBufferContents(N, data)
```

### Remote
Remote buffers are not modifiable by clients