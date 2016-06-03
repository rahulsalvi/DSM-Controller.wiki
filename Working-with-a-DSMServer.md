# DSMServer Usage
## Starting an instance of a DSMServer
Each running DSMServer on a single machine must have a unique server ID  from 0 to 15. To create a new DSMServer with ID X, run
```
> ./DSMServer X
```
## Terminating a DSMServer
Send a running DSMServer a SIGINT to have it close gracefully e.g.
```
> pkill -INT -f "DSMServer X"
```
## Restarting a DSMServer that crashed
Clean up the previous instance with the -r flag, then restart the Server normally
```
> ./DSMServer X -r
> ./DSMServer X
```
These two commands can be wrapped together with the -f flag.
```
> ./DSMServer X -f
```