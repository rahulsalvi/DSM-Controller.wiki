## What are Buffers?
A buffer is a block of memory that will be tracked by a DSMServer. There are three types of Buffer: Local, Local Only, and Remote.

### Local buffers
Local buffers can be modified by clients on the same machine as the server. Each client can register up to 64 local buffers. This does not mean that a client can only modify or read its 64 local buffers, but rather that it can only request that the server track up to 64 local buffers on its behalf. A local buffer is addressed by a unique string.

### Local only buffers
Local only buffers behave like local buffers, but they cannot be accessed by other DSMServers. Each client can register any number of local only buffers.

### Remote buffers
Clients can ask a server to fetch buffers from other servers. These get created as remote buffers. Remote buffers can be read by local clients, but not modified. Remote buffers are addressed by a unique combination of {name, ip address, server ID}. Each client can register any number of remote buffers.