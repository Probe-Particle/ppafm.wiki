This is tutorial for **Linux**, we didn't test the code on other platform

### Really quick start

The quickest start is just to run an example script like `test2.py` from terminal with python.

```
cd PyProbe_nonOrtho
python test2.py
```

the script will automatically 
* recompile the C++ code, 
* load the library, 
* load the input data example, 
* setup and run the simulation 
* and plot the results

### User input without scripting

Even though the code is supposed to be used as python library, and the main mean of usage is to write python scripts, it can be also used fairly well without editing any code, just by modification of input files.

There are three input files:
* `params.ini` - setup parametrs of simulation ( grid, sanning area, tip parameters, conversion and plotting )
* `input.xyz` - setup the geometry of the sample ( using e.g. standard [xyz file format](https://en.wikipedia.org/wiki/XYZ_file_format) )  
* `atomtypes.ini` - define radius and binding energy between pairs of atoms ( used for definition of Lenard-Jones model potential )
