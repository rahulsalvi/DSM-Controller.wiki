## Creating a DSMClient
Each Client that attaches to a DSMServer must have a unique client ID from 0 to 15.
### In C++

### In Python
To create a DSMClient with client ID Y and connect to the server with ID X
```python
import pydsm
client = pydsm.Client(X, Y)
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
To disconnect from a remote buffer with name N, at a server with ID X at IP address Y
```python
client.disconnectFromRemoteBuffer(N,Y,X)
```