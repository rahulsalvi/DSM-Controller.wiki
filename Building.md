After cloning the repository, cd to the base directory and run
```
> mkdir build
> cd build
> cmake ..
> make
```
This will build the project and place the resulting binaries in the build/ directory. To use the python module in a project, you will need to either copy it to a location in your PYTHONPATH, or add the build/ directory to the search paths for python modules. The following snippet may be helpful...
```python
import sys
sys.path.insert(0, '/path/to/library/file')
```
Note: The working branch has the most up-to-date version of the code, but is not necessarily actually working (go figure...). The master branch should always have valid code.
