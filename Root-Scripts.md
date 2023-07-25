# Essential and Executable

The installed code is equipped with these scripts, that are essential for running a simulation of _fm-nc-AFM_ experiment with flexible tip apex, and that can be runned in terminal/PowerShell directly:

* `ppafm-gui` - The do it all script, which can create the _df_ (frequency difference) constant high image basically instantaneously using calculations on GPU, while calculating the Force-Fields, relaxation and force -> _df_ conversion in the background. It is the most convenient way to run the simulations for CO-tip and couple of other examples with its own [wiki page here](https://github.com/Probe-Particle/ppafm/wiki/PPAFM-GUI), while some of the advanced simulations cannot be runned through it.

* `ppafm-generate-ljff` - The first and essential script for the simulations, which translates the geometry of sample provided by means of `*.xyz`, `*.xsf`, `*.cube` and `*.in` files, into a Lennard-Jones(https://en.wikipedia.org/wiki/Lennard-Jones_potential) force-field, which capture the interaction of weakly-interacting particle above the simulated sample surface.

* `ppafm-generate-elff` - Creates 

* `conv_rho.py`, `conv_rho_mini.py`  - Produce Pauli-Forcefield from convolution of tip&sample electron density. It is used with DensityOverlap version of the code [Ruben Perez et.al.]. `conv_rho_mini.py` seems to be just old version and can be deleted.\
   IMPORTAINCE: Essential\
   ACTION: Keep

* `generateElFF_point_charges.py` - generate Electrostatic forcefield using point charges \
   IMPORTAINCE: Essential \
   ACTION:  Keep

* `generateElFF.py` - generate Electrostatic force-field using hartree potential and multiplole by convolution (FFT accelrated) \
   IMPORTAINCE: Essential \
   ACTION:  Keep  (maybe rename generateElFF_Hartree.py or generateElFF_Conv.py ??? )

* `generateLJFF.py` - generate Lennard-Jones force-field \
   IMPORTAINCE: Essential \
   ACTION:  Keep


* `relaxed_scan.py` - do scan with relaxing probe-particle using force-field composed of 2 components (Electrostatics and Lennard-Jones or Morse)  \
   IMPORTAINCE: Essential \
   ACTION: Keep

* `relaxed_scan_PVE.py` - do scan with relaxing probe-particle using force-field composed of 3 components (PVE: P=Pauli from DensityOverlap V=van der Waals from C6/R^6 as atractive part of Lennard-Jones, E=Electrostatics from convolution of Hartree potential and density)  \
   IMPORTAINCE: Essential \
   ACTION: Keep

* `generateTraining_PVE.py` - generate training data for machine-learning using Density-Overlap model \
   IMPORTAINCE: Essential \
   ACTION:  Keep

* `plot_results.py` - load from OutFz.xsf 3D grid (force on relaxed probe-paeticle) and convert them into set of images of df (frequency shift), does also othe post-processing of results. \
   IMPORTAINCE: Essential \
   ACTION:  Keep

# Utilities

* `cube2xsf.py` - Converts .cube file to .xsf file (nothing more, nothing less) \
   IMPORTAINCE: Utility. Not essential for PPAFM but sometimes useful in general \
   ACTION:  Keep

* `evalFFline.py` - Evaluate Lenard-Jones force-field along some 1D line over some sample. I (Prokop Hapala) used it to prepare illustrative figures how the model works when you vary charge (for supplementary of paper about electrostatic distortions).  \ 
   IMPORTAINCE: Not essential, but nice example if you want to dig deeper into probe-particle model properties \
   ACTION:  move to /utils folder ?

* `extract_densities.py` - Utility to extract 1D electron density cuts rho(z) from CHGCAR.xsf above each atom of sample. This is useful to guess parameters of Density-Overlpap model for Pauli, LJ-paremeters, or generally rationalize why some atoms are more or less visible at certain height. \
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

