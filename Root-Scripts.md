# Essential and Executable

The installed code is equipped with these scripts, that are essential for running a simulation of _fm-nc-AFM_ experiment with flexible tip apex, and that can be runned in terminal/PowerShell directly:

### `ppafm-gui` 
The do it all script, which can create the _df_ (frequency difference) constant high image basically instantaneously using calculations on GPU, while calculating the Force-Fields, relaxation and force -> _df_ conversion in the background. It is the most convenient way to run the simulations for CO-tip and couple of other examples with its own [wiki page here](https://github.com/Probe-Particle/ppafm/wiki/PPAFM-GUI), while some of the advanced simulations cannot be runned through it. The possible options for this script are:
```
  -h, --help            show this help message and exit
  -d DEVICE, --device DEVICE
                        Choose OpenCL device.
  -l, --list-devices    List available devices and exit.
  -v VERBOSITY, --verbosity VERBOSITY
                        Set verbosity level (0-2)
```
### `ppafm-generate-ljff` 
The first and essential script for the simulations, which translates the geometry of sample provided by means of `*.xyz`, `*.xsf`, `*.cube` and `*.in` files, into a Lennard-Jones(https://en.wikipedia.org/wiki/Lennard-Jones_potential) force-field, which capture the interaction of weakly-interacting particle above the simulated sample surface. The script always has to be provided with geometry via: `-i YOUR_GEOMETRY_FILE`. **Important** if you calculated electrostatics through Hartree potential, always provide the same `*.cube` or `*.xsf` file as you use for generation of the electrostatic field, otherwise the calculation can be wrong. The possible options for this script are:
```
 -h, --help            show this help message and exit
 -i INPUT, --input=INPUT
                         Input file, supported formats are: .xyz .cube,.xsf
 -f DATA_FORMAT, --data_format=DATA_FORMAT
                         Specify the output format of the vector and scalar
                         field. Supported formats are: xsf,npy
 --noPBC               pbc False
 -E, --energy          Compute potential energy (not just Force)
 --ffModel=FFMODEL     kind of potential 'LJ','Morse','vdW'
```
### `ppafm-generate-elff`
Creates an electrostatic field around the sample, if the Hartree potential is provided through `*.xsf` or `*.cube` format. This is important, when you consider that most of the flexible tip apices are charged, or they are different multipoles, which can change the shape of the visualized sample surface. The calculated force-field is always periodic. The script always has to be provided with the Hartree potential via: `-i YOUR_HARTREE_POTENTIAL_FILE`. The possible options for this script are:
```
  -h, --help            show this help message and exit
  -i INPUT, --input=INPUT
                        format of input file
  --tip_dens=TIP_DENS   tip denisty file (.xsf)
  --doDensity           do density overlap
  --Rcore=RCORE         Width of nuclear charge density blob to achieve charge
                        neutrality [Angstroem]
  -t TIP, --tip=TIP     tip model (multipole) {s,pz,dz2,..}
  --tilt=TILT           tilt of tip electrostatic field (radians)
  -E, --energy          pbc False
  --noPBC               pbc False
  -w SIGMA, --sigma=SIGMA
                        gaussian width for convolution in Electrostatics
                        [Angstroem]
  -f DATA_FORMAT, --data_format=DATA_FORMAT
                        Specify the output format of the vector and scalar
                        field. Supported formats are: xsf,npy
  --KPFM_tip=KPFM_TIP   read tip density under bias
  --KPFM_sample=KPFM_SAMPLE
                        read sample hartree under bias
  --Vref=VREF           Field under the KPFM dens. and Vh was calculated in
                        V/Ang
  --z0=Z0               heigth of the topmost layer of metallic substrate for
                        E to V conversion (Ang)
```
### `ppafm-generate-elff-point-charges` 
Creates an electrostatic field around the sample, if the (approximate projection of) atomic charges are provided in the `*.xyz` file as _the last column_ . This is important, when you consider that most of the flexible tip apices are charged, or they are different multipoles, which can change the shape of the visualized sample surface. The calculated force-field is always periodic. The script always has to be provided with the Hartree potential via: `-i YOUR_XYZ_FILE_WITH_CHARGES`. The possible options for this script are:
```
  -h, --help            show this help message and exit
  -i INPUT, --input=INPUT
                        format of input file
  -t TIP, --tip=TIP     tip model (multipole)
  -E, --energy          pbc False
  --noPBC               pbc False
  -f DATA_FORMAT, --data_format=DATA_FORMAT
                        Specify the output format of the vector and scalar
                        field. Supported formats are: xsf,npy
```
### `ppafm-relaxed-scan`
The essential script for the simulations, which loads the calculated force fields - if you consider zero charge, then only the Lennard-Jones force-field is loaded and considered - and relax the _Probe Particle_ according to the force-fields of the sample and force-field of the tip. (Additional information about the forces is provided [here](https://github.com/Probe-Particle/ppafm/wiki/Forces)). The output are forces acting on the tip in the _z_ direction. This is the second step of the simulation, after creating the force field. The possible options for this script are:
```
  -h, --help            show this help message and exit
  -k KLAT, --klat=KLAT  tip stiffenss [N/m]
  --krange=KRANGE       tip stiffenss range (min,max,n) [N/m]
  -q CHARGE, --charge=CHARGE
                        tip charge [e]
  --qrange=QRANGE       tip charge range (min,max,n) [e]
  -b, --boltzmann       calculate forces with boltzmann particle
  --bI                  calculate current between boltzmann particle and tip
  --pos                 save probe particle positions
  --disp                save probe particle displacements
  --vib=VIB             map PP vibration eigenmodes; 0-just eigenvals; 1-3
                        eigenvecs
  --tipspline=TIPSPLINE
                        file where spline is stored
  --rotate=ROTATE       rotates sampling in xy-plane
  -f DATA_FORMAT, --data_format=DATA_FORMAT
                        Specify the input/output format of the vector and
                        scalar field. Supported formats are: xsf,npy
  -V VBIAS, --Vbias=VBIAS
                        Aplied bias [V]
  --Vrange=VRANGE       Bias range [V]
  --pol_t=POL_T         scaling factor for tip polarization
  --pol_s=POL_S         scaling factor for sample polarization
```
### `ppafm-plot-results`
The essential script and last part for the simulations and  which loads the calculated forces acting on the tip in the _z_ direction and if `--df` flag is used, it calculates the _df_ from it and plot it into images of different heights. On top of it, it can also print it in various formats, or plot/print other things, that are connected with _fm-nc-AFM_ measurements. The possible options for this script are:
```
  -h, --help            show this help message and exit
  -k KLAT, --klat=KLAT  tip stiffness [N/m]
  --krange=KRANGE       tip stiffenss range (min,max,n) [N/m]
  -q Q                  tip charge [e]
  --qrange=QRANGE       tip charge range (min,max,n) [e]
  -a A                  oscilation amplitude [A]
  --arange=ARANGE       oscilation amplitude range (min,max,n) [A]
  --iets=IETS           mass [a.u.]; bias offset [eV]; peak width [eV]
  -V VBIAS, --Vbias=VBIAS
                        Aplied field [eV/Ang]
  --Vrange=VRANGE       set of bias to perform the scan under
  --LCPD_maps           print LCPD maps
  --z0=Z0               heigth of the topmost layer of metallic substrate for
                        E to V conversion (Ang)
  --V0=V0               Empirical LCPD maxima shift due to mesoscopic
                        workfunction diference
  --df                  plot images for dfz
  --save_df             save frequency shift as df.xsf
  --Laplace             plot Laplace-filtered images and save them
  --pos                 save probe particle positions
  --atoms               plot atoms to images
  --bonds               plot bonds to images
  --cbar                plot bonds to images
  --WSxM                save frequency shift into WsXM *.dat files
  --bI                  plot images for Boltzmann current
  -f DATA_FORMAT, --data_format=DATA_FORMAT
                        Specify the input/output format of the vector and
                        scalar field. Supported formats are: xsf,npy
  --noPBC               pbc False
```

# CLI

If you [compile a version with provided source](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#build-from-source) in [_ppafm/cli_](https://github.com/Probe-Particle/ppafm/tree/main/ppafm/cli) you can find these following scripts, which can be used for some advanced usage:

* `conv_rho.py` - Produce Pauli-Forcefield from convolution of tip & sample electron density. It is used with Density Overlap version of the code [Ruben Perez et.al.]. 

* `generateDFTD3` - Generate Grimme DFT-D3 vdW force field using the Becke-Johnson damping function. The generated force field is saved to FFvdW_{x,y,z}.

* `generateElFF.py` - the same as [`ppafm-generate-elff`](https://github.com/Probe-Particle/ppafm/wiki/Root-Scripts#ppafm-generate-elff)

* `generateElFF_point_charges.py` - the same as [`ppafm-generate-elff-point-charges`](https://github.com/Probe-Particle/ppafm/wiki/Root-Scripts#ppafm-generate-elff-point-charges)

* `generateLJFF.py` - the same as [`ppafm-generate-ljff`](https://github.com/Probe-Particle/ppafm/wiki/Root-Scripts#ppafm-generate-ljff)

* `generateTraining_PVE.py` - generate training data for machine-learning using Density-Overlap model

* `plot_results.py` - the same as [`ppafm-plot-results`](https://github.com/Probe-Particle/ppafm/wiki/Root-Scripts#ppafm-plot-results)

* `relaxed_scan.py` - the same as [`ppafm-relaxed-scan`](https://github.com/Probe-Particle/ppafm/wiki/Root-Scripts#ppafm-relaxed-scan)

* `relaxed_scan_PVE.py` - do scan with relaxing probe-particle using force-field composed of 3 components (PVE: P=Pauli from DensityOverlap V=van der Waals from C6/R^6 as atractive part of Lennard-Jones, E=Electrostatics from convolution of Hartree potential and density)

To get additional information about provided script options use: `-h` flag.

# Utilities

Additional scripts can be found in [_ppafm/cli/utilities_](https://github.com/Probe-Particle/ppafm/tree/main/ppafm/cli/utilities)

* `cube2xsf.py` - Converts `.cube` file to `.xsf` file (nothing more, nothing less)

* `evalFFline.py` - Evaluate Lenard-Jones force-field along some 1D line over some sample. Prokop Hapala used it to prepare illustrative figures how the model works when you vary charge ([for supplementary of paper about electrostatic distortions - Nat. Commun. 7, 11560 (2016)](https://static-content.springer.com/esm/art%3A10.1038%2Fncomms11560/MediaObjects/41467_2016_BFncomms11560_MOESM970_ESM.pdf)). 

* `extract_densities.py` - Utility to extract 1D electron density cuts rho(z) from CHGCAR.xsf above each atom of sample. This is useful to guess parameters of Density-Overlap model for Pauli, LJ-paremeters, or generally rationalize why some atoms are more or less visible at certain height. Recently used to fit the atom sizes of ionic materials (calcite) in [J. Phys. Chem. Lett.  2023, 14, 7, 1983–1989](https://pubs.acs.org/doi/full/10.1021/acs.jpclett.2c03243) \
   IMPORTAINCE: Utility. Not essential for PPAFM but sometimes useful in general \
   ACTION:  move to /utils folder ?

* `fitFz.py` -  Extract 1D cuts F(z) form sumulated force-field and conduct polynominal fit. We (Prokop Hapala) used it in paper with Nadine van der Heiden & Ingmaer Swart. \
   IMPORTAINCE: Utility. Not essential for PPAFM but sometimes useful in general \
   ACTION:  move to /utils folder ?

* `plot_Quad.py` - load cut of some .xsf or .cube file and make 2D cut along some Quad with 4 abitrary corners \
   IMPORTAINCE: Not essential, but may be useful utility in general \
   ACTION:  move to /utils folder or delete

* `plotZcurves.py` - plot some 1D cuts (e.g. F(z) curves) form abitrary 3D grid (.xsf, .cube) at points in specified'curve_points.ini' \
   IMPORTAINCE: Not essential \
   ACTION: move to /dev folder or delete

* `xsf2png.py` - takes arbitrary 3D grid in .xsf format and plot it slice-by-slice into .png images \
    IMPORTAINCE: Not essential, but useful utility in general \
   ACTION: move to /utils

# GUI

* `ExpShifter.py` - GUI for shifting experimental AFM images (reference data) to compare them with machine-learned predictions. Used by Prokop Hapala & Fedor Urtiev when working on ASD-AFM paper.   \
   IMPORTAINCE: Utility. Not essential for PPAFM but sometimes useful in general \
   ACTION:  move to /utils or /GUI folder ?

* `GUILJ.py` - interactive GUI with OpenCL and Lennard-Jones potential, reworked by Niko Oinnonen \
   IMPORTAINCE: Essential \
   ACTION:  Keep, or move to /utils or /GUI folder ?

* `GUIMorse.py` - interactive GUI with OpenCL and Morse potnetial potential, not sure  \
   IMPORTAINCE: Not sure about relation with GUILJ.py \
   ACTION:  Merge with GUILJ.py into single program with switch?

* `Viewer.py` - GUI to load .xsf files and view it (brows over slices). Not sure if it is working right now. \
   IMPORTAINCE: Not essential, but perhaps useful utility in general \
   ACTION: move to /gui or /utils

# Dev

* `compress_rho.py` - experimenting with lossy compression (approximation) of electron density grids to use less space on disk  \
   IMPORTAINCE: experimental / development \
   ACTION: remove or move to /dev folder

* `convolvePot.py` - Produce density-distribution of free moving atoms (e.g. H2,D2,Xe) on substrate to e.g. Xe Flower around CO or some experiment of Jasha Repp. We (Prokop Hapala+Odrej Krejci) did it some time ago to explain few particular experiments, there is not much general use. \
   IMPORTAINCE: Not essential, but may be useful in special occasions \
   ACTION:  move to /dev folder

* `fitMultipoles.py` -  Atempt to approximate electrostatic field in .xsf file by multipole expansion centred at apex atom. Not sure if it is working properly, maybe just work-in-progress. \
   IMPORTAINCE: experimental / development \
   ACTION:  move to /dev folder

* `fitPauli.py` - Atempt to model Pauli repulsion between two atoms using some simple mode. Don't remember exactly what it its doing and what was the input  \
   IMPORTAINCE: experimental / development \
   ACTION:  move to /dev folder

# Alixander

* `fitting.py` - Fit ProbePartilce parameters on DFT reference data. Done by Alixander Yakutovich. \
   IMPORTAINCE: experimental / development \
   ACTION:  move to /dev folder

* `plot_Line.py` -plot line profile. Done by Alixander Yakutovych when he was fitting PPM parameters on DFT reference. \
   IMPORTAINCE: Not essential \
   ACTION:  move to /dev folder or delete

* `plotZ.py` - plot some 1D figures of frequencyshift fitted on reference data. Made by Alixander Yakutovich when fitting PPM params on DFT reference. \
   IMPORTAINCE: Not essential \
   ACTION: move to /dev folder or delete

# Other, perhaps redudant

* `runOpenCLbatch.py`,`runOpenCLbatchRot_class.py`,`runOpenCLbatchRot.py`,`runOpenCLbatchRot2.py`   - generate training data using OpenCL version of the code. Perhaps the latest is `runOpenCLbatchRot_class.py` and other should be deleted, but not sure \
   IMPORTAINCE: Not sure which is latest \
   ACTION: try merge with other `runOpenCLbatch_*.py`, see which is latest

* `subChgCore.py`,`subChgCore_cpp.py` - Substract core density from CHGCAR to compensate positive ions and get something like density difference (SCF-Neutral atom). Not sure which is latest, perhaps _cpp. But this function is already done in HighLevel.py PPH.subtractCoreDensities() which is used in generateElFF.py \
   IMPORTAINCE: Not essential, perhaps just developement/debugging \
   ACTION: move to /dev or delete

* `plot_slices_dat.py` - load data from `.dat` and put them into `.npy` and plot them using imshow. \
   IMPORTAINCE: Not essential \
   ACTION:  move to /utils or delete

* `photonMap.py` - Light-STM simulation (done by Prokop Hapala, Martin Svec, Sofia Canola). But it should be just in PhotonMap branch \
   IMPORTAINCE: Essential, Development \
   ACTION:  Move to /dev, it should be resolved when mering PhotonMap branch

* `photonMapGUI.py` - Light-STM simulation GUI (done by Prokop Hapala). But it should be just in PhotonMap branch \
   IMPORTAINCE: Essential, Development \
   ACTION:  Move to /dev, it should be resolved when mering PhotonMap branch

