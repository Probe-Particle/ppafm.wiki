
# Probe Particle Model

This is implementation of efficient and simple model for simulation of High-resolution atomic force microscopy (AFM), scanning probe microscopy (STM) and inelastic tunneling microscopy (IETS) images using classical forcefileds.

There are two versions of the code:
* currently developed Python/C++ version in PyProbe_nonOrtho ( branch **master** )
* Legacy fortran version in SHTM_springTip2, ( branch **fortran** ) , details about this version are described [here](http://nanosurf.fzu.cz/wiki/doku.php?id=probe_particle_model) 

# C++ & Python version

## Code structure 

The code is divided into Python and C++, where performance intensive computations are done in C++ and python is used as convenient scripting interface for doing tasks like file I/O, plotting, memory management. For binding of Python and C++ is used python [ctypes] (https://docs.python.org/2/library/ctypes.html) library. 

### dependencies:
* **C++** : g++ ( tested with g++ (Ubuntu 4.8.1-2ubuntu1~12.04) 4.8.1 ),  
* **Python** : python ( 2.7.3 ), numpy (1.9.2), matplotlib ( 1.4.3 ), ctypes ( 1.1.0 )

### C++ source:
* `ProbeParticle.cpp` - implementation of all performance intensive ProbeParticle model as dynamic library which can be called dynamically from python.
* `Vec3.cpp`,`Mat3.cpp`  math subroutines for operations with 3D vectors and metrices

### Python source:
* `ProbeParticle.py` - Interface between C++ core and python ising C-types. Here are also defined some python rutines like: 
* * conversion from Force to frequency shift ( `Fz2df` ), 
* * evaluation of Lenard-Jones coeffitints ( `getAtomsLJ` ), 
* * copy sample geometry to simulate periodic boundary condition ( `PBCAtoms` ),
* * automatic setup of imagining area acroding to geometry of nonperiodic sample ( `autoGeom` ),   
* * and default parameters of simulation ( `params` ) with subroutine to read this parameters from a file ( `loadParams` )
* `test2.py`, `testServer2.py` - two examples of python scripts with run actual computations using ProbeParticle library. The idea is that this files can be modified by user to match particular task. 
* `basUtils.py` - routines for loading of molecule geometry from [xyz-format](https://en.wikipedia.org/wiki/XYZ_file_format), ( `loadAtoms` ), finding bonds and other.
* `Element.py` and `elements.py` contains just parameters of atoms form periodic table ( like effective raidus, color for visualization etc. ). It is used by `basUtils.py`. 

### References

* [Prokop Hapala, Georgy Kichin, Christian Wagner, F. Stefan Tautz, Ruslan Temirov, and Pavel Jelínek, Mechanism of high-resolution STM/AFM imaging with functionalized tips, Phys. Rev. B 90, 085421 – Published 19 August 2014](http://journals.aps.org/prb/abstract/10.1103/PhysRevB.90.085421)

* [Prokop Hapala, Ruslan Temirov, F. Stefan Tautz, and Pavel Jelínek, Origin of High-Resolution IETS-STM Images of Organic Molecules with Functionalized Tips, Phys. Rev. Lett. 113, 226101 – Published 25 November 2014,](http://journals.aps.org/prl/abstract/10.1103/PhysRevLett.113.226101) 