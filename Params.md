Simulation parameters to ppafm can be set by multiple ways:

* using command line arguments of the scripts
* using `params.ini` file put in simulation folder (if no such file is provided defaults are read from folder [defaults/params.ini](https://github.com/Probe-Particle/ppafm/blob/main/ppafm/defaults/params.ini])
* All valid parameters are listed in `ppafm.params` dictionary which is defined (here)[https://github.com/Probe-Particle/ppafm/blob/931e3485351509b46597054822cd5e335bf5f1fd/ppafm/common.py#L17]

Meaning of these parameters is following:


| Parameter    | Default value | Type      | description |
|--------------|---------------|-----------|------------|
| 'PBC'       | True      | Bool       |use periodic boundary conditions for calculating grid forcefield? |

```
# ====== Grid-Forcefield Parameters
'PBC': True,                                                    # 
'nPBC' :       np.array( [      1,        1,        1 ] ),      # [1] number of cell replicas along each lattice vector when PBC is ON
'gridN':       np.array( [ -1,     -1,   -1   ] ).astype(int),  # [1] number of sampling points along each lattice vector for grid forcefield
'gridA':       np.array( [ 12.798,  -7.3889,  0.00000 ] ),      # [A] lattice vector a of the  grid forcefield
'gridB':       np.array( [ 12.798,   7.3889,  0.00000 ] ),      # [A] lattice vector b of the  grid forcefield
'gridC':       np.array( [      0,        0,      5.0 ] ),      # [A] lattice vector c of the  grid forcefield
'FFgrid0':     np.array( [ -1.0, -1.0, -1.0 ] ),                # [A] ?????? does not seem to be used anywhere
'FFgridA':     np.array( [ -1.0, -1.0, -1.0 ] ),                # [A] ?????? does not seem to be used anywhere  
'FFgridB':     np.array( [ -1.0, -1.0, -1.0 ] ),                # [A] ?????? does not seem to be used anywhere
'FFgridC':     np.array( [ -1.0, -1.0, -1.0 ] ),                # [A] ?????? does not seem to be used anywhere 
'moleculeShift':  np.array( [  0.0,      0.0,    0.0 ] ),       # [A] ?????? does not seem to be used anywhere 

# ====== Forcefield-Model parameters
'ffModel':     'LJ',                                            # London+Pauli potential model 'Morse' or 'LJ' (if Pauli computed by 
'vdWDampKind' : 2,                                             # kind of damping function used when  ffModel==`vdW` (together with density-overlap) 
'Apauli':    18.0,                                              # [1] Amplitude for density-overlap E_paul =Apauli*(rho_tip*rho_sample)^Bpauli
'Bpauli':     1.0,                                              # [1] Exponent  for density-overlap E_paul =Apauli*(rho_tip*rho_sample)^Bpauli
density-overlap use just 'vdW' ) 
'Rcore':    0.7,                                                # Radius of core-density subtracted from input density of grid to ensure neutrality of atoms (simulate charge of nuclei or of neutral atom)

# ====== Tip Parameters
'probeType':   'O',                                             # type of probe atom (oxygen by default)
'charge':      0.00,                                            # [e] Charge of probe atom (if tip density not provided)
'r0Probe'  :  np.array( [ 0.00, 0.00, 4.00] ),                  # [A] equilibirum position of probe particle under the tip (with respect to 
anchor point)
'tip':  's',                                                    # tip electrostatics model if no tip-charge density is provided, typical choice s,pz,dz2, for other see  here:https://github.com/Probe-Particle/ppafm/blob/4ddfa0485e49a73c4611a159402860498f5e6300/ppafm/HighLevel.py#L223
'sigma': 0.7,                                                   # [A] radius of gaussian tip charge density when no tip-charge density is provided
'stiffness':  np.array( [ -1.0, -1.0, -1.0] ),                  # [N/m] stiffness of probe particle x,y, and radial, if negative klat,krad is used
'klat': 0.5,                                                    # [N/m] lateral stiffness (tilt; used if stiffness vector is <0)
'krad': 20.00,                                                  # [N/m] radial stiffness (bond length; used if stiffness vector is <0) 

# ====== Scan Parameters
'scanStep': np.array( [ 0.10, 0.10, 0.10 ] ),                   #  [A] sampling step of 3D voume of resulting AFM Force (resp. df) data grid    
'scanMin': np.array( [   0.0,     0.0,    5.0 ] ),              #  [A] start of scanning volume grid (with respect to sample coordinates)
'scanMax': np.array( [  20.0,    20.0,    8.0 ] ),              #  [A] end   of scanning volume grid (with respect to sample coordinates)
'scanTilt': np.array( [  0.0,    0.0,   -0.1 ] ),               #  [A] tip oscillation direction when tiltedScan==True
'tiltedScan': False,                                            #  optionaly the tip can oscillate in tilted direction (e.g. in Lateral-mode AFM) [Experimental]  

# ====== Conversion parameters  Fz->df  (for Giessible's Formula)
'kCantilever'  :  1800.0,                                       #  [N/m] Cantilever stiffness 
'f0Cantilever' :  30300.0,                                      #  [Hz]  Cantilever base frequency
'Amplitude'    :  1.0,

# ====== Ploting / Convertions parameters
'plotSliceFrom':  16,                                          # [1] first z-slice for plottig from computed df-grid
'plotSliceTo'  :  22,                                          # [1] last  z-slice for plottig from computed df-grid
'plotSliceBy'  :  1,                                           # [1] ploting z-density, e.g. if 1 plot every slice, if 2 plot every 2nd slice etc... 
'imageInterpolation': 'bicubic',                               # interpolation used in matplotlib.imshow() for pliting df-images
'colorscale'   : 'gray',                                       # colorscale used in matplotlib.imshow() for ploting df-images
'colorscale_kpfm'   : 'seismic',                               # colorscale used in matplotlib.imshow() for ploting kpfm-images
'ddisp'        :  0.05,                                        # [A] displacement used for computing probe-parcile vibration modes for IETS
'aMorse'       :  -1.6,                                        # [1/A] Exponent for morse potnetial E_Morse=E0*(1-exp(aMorse*|r-r|))^2

# ====== Parameters for KPFM or STM ? Not sure have to aks Ondrej or Arelio
'tip_base':  np.array( ['None', 0.00 ]),                       # ???? perhaps not used, probably some additional poential form tip on which  probe-particle is anchored              
'Rtip'         :  30.0,                                        # ???? perhaps not used Rtip 
'permit'       :  0.00552634959,                               # ???? Permitivity? This is certainly from Aurelio/KPFM ?
'Vrange':   0.0,                                               # ???? Randge of voltage - seems to be from Aurelio/KPFM ? or STM ? 
```
