Simulation parameters to ppafm can be set by multiple ways:

* using command line arguments of the scripts
* using `params.ini` file put in simulation folder (if no such file is provided defaults are read from folder [defaults/params.ini](https://github.com/Probe-Particle/ppafm/blob/main/ppafm/defaults/params.ini])
* All valid parameters are listed in `ppafm.params` dictionary which is defined (here)[https://github.com/Probe-Particle/ppafm/blob/931e3485351509b46597054822cd5e335bf5f1fd/ppafm/common.py#L17]

Meaning of these parameters is following:

```
'PBC': True,                                                    # use periodic boundary conditions for calculating grid forcefield?
'nPBC' :       np.array( [      1,        1,        1 ] ),      # number of cell replicas along each lattice vector when PBC is ON
'gridN':       np.array( [ -1,     -1,   -1   ] ).astype(int),  # number of sampling points along each lattice vector for grid forcefield
'gridA':       np.array( [ 12.798,  -7.3889,  0.00000 ] ),      # lattice vector a of the  grid forcefield
'gridB':       np.array( [ 12.798,   7.3889,  0.00000 ] ),      # lattice vector b of the  grid forcefield
'gridC':       np.array( [      0,        0,      5.0 ] ),      # lattice vector c of the  grid forcefield
'FFgrid0':     np.array( [ -1.0, -1.0, -1.0 ] ),                # ?????? does not seem to be used anywhere
'FFgridA':     np.array( [ -1.0, -1.0, -1.0 ] ),                # ?????? does not seem to be used anywhere  
'FFgridB':     np.array( [ -1.0, -1.0, -1.0 ] ),                # ?????? does not seem to be used anywhere
'FFgridC':     np.array( [ -1.0, -1.0, -1.0 ] ),                # ?????? does not seem to be used anywhere 
'moleculeShift':  np.array( [  0.0,      0.0,    0.0 ] ),       # ?????? does not seem to be used anywhere 
'probeType':   'O',                                             # type of probe atom (oxygen by default)
'charge':      0.00,                                            # Charge of probe atom (if tip density not provided)
'Apauli':    18.0,                                              # Amplitude for density-overlap E_paul =Apauli*(rho_tip*rho_sample)^Bpauli
'Bpauli':     1.0,                                              # Exponent  for density-overlap E_paul =Apauli*(rho_tip*rho_sample)^Bpauli
'ffModel':     'LJ',                                            # London+Pauli potential model 'Morse' or 'LJ' (if Pauli computed by density-overlap use just 'vdW' ) 
'Rcore':    0.7,                                                # Radius of core-density subtracted from input density of grid to ensure neutrality of atoms (simulate charge of nuclei or of neutral atom)
'r0Probe'  :  np.array( [ 0.00, 0.00, 4.00] ),                  # equilibirum position of probe particle under the tip (with respect to anchor point)
'stiffness':  np.array( [ -1.0, -1.0, -1.0] ),                  # stiffness of probe particle x,y, and radial, if negative klat,krad is used
'klat': 0.5,                                                    # lateral stiffness (tilt; used if stiffness vector is <0)
'krad': 20.00,                                                  # radial stiffness (bond length; used if stiffness vector is <0) 
'tip':  's',                                                    # tip electrostatics model, typical choice s,pz,dz2, for other see  here:https://github.com/Probe-Particle/ppafm/blob/4ddfa0485e49a73c4611a159402860498f5e6300/ppafm/HighLevel.py#L223
'sigma': 0.7,
'scanStep': np.array( [ 0.10, 0.10, 0.10 ] ),
'scanMin': np.array( [   0.0,     0.0,    5.0 ] ),
'scanMax': np.array( [  20.0,    20.0,    8.0 ] ),
'scanTilt': np.array( [  0.0,    0.0,   -0.1 ] ),
'tiltedScan': False,
'kCantilever'  :  1800.0,
'f0Cantilever' :  30300.0,
'Amplitude'    :  1.0,
'plotSliceFrom':  16,
'plotSliceTo'  :  22,
'plotSliceBy'  :  1,
'imageInterpolation': 'bicubic',
'colorscale'   : 'gray',
'colorscale_kpfm'   : 'seismic',
'ddisp'        :  0.05,
'aMorse'       :  -1.6,
'tip_base':  np.array( ['None', 0.00 ]),
'Rtip'         :  30.0,
'permit'       :  0.00552634959,
'Vrange':   0.0,
'vdWDampKind' : 2,
```
