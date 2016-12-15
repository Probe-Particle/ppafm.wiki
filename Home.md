
# Probe Particle Model

This is implementation of efficient and simple model for simulation of High-resolution atomic force microscopy (AFM), scanning probe microscopy (STM) and inelastic tunneling microscopy (IETS) images using classical forcefields.

The code has a form of python module which imports C/C++ library using `ctypes`. This way it should be very friendly to any further development and integration to other projects.

## Quick start

#### Interactive web-page

The quick essence of the simulation (without downloading, installation and compilation) can be seen from our [web-page](http://nanosurf.fzu.cz/ppr/). However computational power is limited and this server is not guarantied to work all time.

#### Installation & Compilation

Simply clone the the gihub repository using 

`> git clone https://github.com/ProkopHapala/ProbeParticleModel.git` 

The code depend only on `Python 2.7` with standard `numpy` and `matplotlib` modules and `g++` compiler ( if you use different C/C++ compiler it should be possible but you should edit [makefile](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/cpp/Makefile) ). Otherwise it is completely self-contained. 

The code is developed and tested on LINUX. Installation on Windows or OSX should be also possible using `minGW`, but it is not tested and covered in our documentation.

The C++ part of code is automatically recompiled every time you import the library in python. This makes debugging easier since you are sure you work with up-to-date C++ code. On the other hand is may cause some problem for Windows or OSX. In case you need to switch it off please edit corresponding [cpp_utils.make() procedure](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/cpp_utils.py)
   
#### Examples

We have prepared a few `[examples](https://github.com/ProkopHapala/ProbeParticleModel/tree/master/examples)` which should run out-of-the-box under LINUX just by running `run.sh` bash script. This include 
 - very simple and fast calculation of [Graphene with nitrogen defects](https://github.com/ProkopHapala/ProbeParticleModel/tree/master/examples/Graphene) using point-charge model of electrostatics 
 - And a bit more sophisticated calculation of monolayer of PTCDA molecule on Ag111 with DFT Hartree potential as input. The Hartree potential in `LOCPOT.xsf` is downloaded automatically by `wget` from our hosting.

#### Running calculations

As you can see from the content of the directories 2 input files are required:
  1. `params.ini` which contains input parameters of simulation
  2. `*.xyz` which contains input atomistic geometry (first column atom type, followed by 3 collumns of x,y,z cartesian coordinates of the atom, followed by optinal column of atomic charges ) ... [see example](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/examples/Graphene/Gr6x6N3hole.xyz)   
     - In more sophisticated calculations you can use Hartree potential from DFT calculation instead of atomic charges, in this situation both the atomic geometry can be read from single '*.xsf' file as can be seen in `https://github.com/ProkopHapala/ProbeParticleModel/tree/master/examples/PTCDA_Hartree`

As you can see in [run.sh](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/examples/Graphene/run.sh) the calculation is composed of 3 independent steps:
 1. **Calculation of Lennard-Jones and Electrostatic forcefield over sample**. This is done running script
```python generateLJFF.py -i input.xyz -q``` 
if you use point-charge electrostatics model and geometry in `input.xyz` or by 
```
python generateElFF.py -i LOCPOT.xsf
python generateLJFF.py -i LOCPOT.xsf
```
if you have Hartree potential and geometry stored in LOCPOT.xsf file ( LOCPOT.xsf can be generated e.g. from [VASP](https://www.vasp.at/) using [v2xsf](http://theory.chm.tu-dresden.de/~jk/software.html utility, we also tried hartree potential generated from [FHI-aims](https://aimsclub.fhi-berlin.mpg.de/) and [Fireball](https://sites.google.com/site/fireballofficialsite/home)).

Output `FFLJ_?.xsf` is x,y,z component of Lenard-Jones force in units `[eV/Angstroem]` for posistion of Probe-Particle samplen on grid defined by sampling of input LOCPOT.xsf or defined by `gridA,gridB,gridC,gridN` parameters in `parameters.ini` (dictionary of all parameters can be found in [pyProbeParticle.common.params](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/common.py))

The `FFel_?.xsf` contains x,y,z component of Electrostatic filed in `[V/Angstroem]` (scaling by probe charge `Q` is done only in relaxed scan procedure)  

 2. **Relaxed scan of tip over sample**, where position of probe particle is relaxed in order to minimize its total energy, i.e. to find balance of force between forces from tip and sample. The sample force is found by interpolation of total force-filed obtained `Ftot = FFLJ + Q*FFel`. Spring-potential from tip. This is done by executing script
```python ../../relaxed_scan.py -k 0.5 --qrange -0.05 0.0 2 --pos``` where `-k` denotes tip stiffness in `[N/m]`; `--qrange` range of charges on probe particle; and `--pos` indicates that beside the force also relaxed positions of probe particle should be exported. The results for different stiffness and probe charge are stored to independent directories. 

 3. **Plotting**, where we just read output `OutFz.xsf` and `PPpos_?.xsf` and generate set of images from it. Here  we also convert of vertical force `Fz` to frequency shift `df` for given osicillation amplitudes set by `-a` or `--arange` and given parameters of the cantilever `kCantilever,f0Cantilever`. This is done be executing script  
```
python ../../plot_results.py -k 0.5 --qrange -0.05 0.0 2 --arange 0.5 2.0 2 --pos --df 
```   
this is the only part of the procedure where dependence on `matplotlib` is requred. Instead you can also also use other visualization tools


















* Legacy fortran version in SHTM_springTip2, ( branch **fortran** ) , details about this version are described [here](http://nanosurf.fzu.cz/wiki/doku.php?id=probe_particle_model) ( NOTE: only in this legacy version is currently implemented dynamical matrix computation of vibrational frequency used for IETS imagining )



# C++ & Python version

## Examples of results
![](https://github.com/ProkopHapala/ProbeParticleModel/blob/wiki/IMG/PTCDA.png)

_Example of Simulated (right) and experimental (left) High resolution AFM image of self assembled monolayer of PTCDA molecules on Ag(111) surface with Xe tip ( at liquid helium temperature with collibry senzor )_


## How it works

The code consider basically tree types of interaction between tip ( PP particle) and sample.
* Pauli-repulsion ( currently approximated by repulsive part of Lenard-Jones potential `r^-12` )
* van der Waals attraction ( currently approximated by attractive part of Lenard-Jones potential `r^-6` )
* electrostatic ( currently can be computed as coulomb pairwise interaction between PP and point charges in centers of atoms of sample, or by reading electrostatic force-field obtained by derivative of sample Hartree potential as described in supplementary of [this paper](http://journals.aps.org/prl/supplemental/10.1103/PhysRevLett.113.226101/SI-IETS_v2.pdf).

The computation of images is divided into two parts:
* precompute vector Forcefield ( Fx(x,y,z), Fy(x,y,z), Fz(x,y,z) ) over sample and store it on a 3D-grid. ( see `getLenardJonesFF` and `getCoulombFF` functions for more details ). After individial components of forcefiled are sampled ( i.e. Lenard-Jones and electrostatic ) they are summed up to form one single total effective forcefield in which Probe-Particle moves.
* relax Probe-Particle attached to the tip under influence of the total effective forcefield. The relaxation of Probe-Particle is done using "Fast Inertial Realxation Engine" (FIRE) algorithm ( see.   
 [_Bitzek, E., Koskinen, P., Gähler, F., Moseler, M. & Gumbsch, P. Structural relaxation made simple. Phys. Rev. Lett. 97, 170201 (2006)._](http://users.jyu.fi/~pekkosk/resources/pdf/FIRE.pdf) implemented in `FIRE:move()` function. In each step of relaxation the forcefield on the grid is interpolated in `interpolate3DvecWrap` function, considering periodic boundary condition. 
From python the relaxation is called as `relaxTipStroke` function providing 1D-array of tip positions, and obtaining back 1D-array of Probe-Particle position after the relaxation and of force between tip ProbePartcile and sample at that position. The lateral scan in (x,y) to obtained stack of images is done by calling `relaxTipStroke` at different (x,y) position of tip, where each call of `relaxTipStroke` does one approach along z-direction. This correspond 

#### Why it is splitted like this ?
This splitting of computation ( first sampling of forcefiled on the grid, and than relaxation using interpolation) has several advantages over strightforward computation of interaction on the fly during relaxation process. 
* **It is faster** - if there is ~100 atoms of sample, summing over each pairwise Lennard-Jones interactions, is much slower, than just interpolating the forcefield from the grid. Because force evaluation is done several-times for each voxel of the 3D scanning grid, it is more efficient to precompute it just once for each voxel, and then interpolate.
* **It is more flexible and general** - Decoupling of relaxation process and computation of forcefiled allows us to plug-in any forcefield. The original motivation was to used electrostatic forcefield obtained from Hartree potential from DFT calculation. However, it is not limited to that. We can plug in e.g. a derivative of potential energy of probe peraticle (i.e. Xe or CO ) obtained by scanning it in DFT code, in similar way as Guo did in ( [Guo, C. A High-Resolution Model for Non-Contact Atomic Force Microscopy with a Flexible Molecule on the Tip Apex. J. Phys. Chem. C 141229184529007 (2014). doi:10.1021/jp511214e](http://pubs.acs.org/doi/abs/10.1021/jp511214e) ). The only limitation here is computational cost of obtaining such potential from ab-initio calculation.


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