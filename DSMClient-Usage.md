## Creating a DSMClient
Each Client that attaches to a DSMServer must have a unique client ID from 0 to 15.
### In C++

### In Python
To create a DSMClient with client ID Y and connect to the server with ID X
```python
import pydsm
client = pydsm.Client(X, Y)
```
