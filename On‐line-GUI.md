Can be found [here](https://prokophapala.github.io/web_physics/ppafm_web/). 

<img width="626" height="214" alt="image" src="https://github.com/user-attachments/assets/940d8668-8f58-4254-9c97-79e14e8b8cff" />

# Parameters explanation.
## View:
- **Plane height**: how high the scan-was taken with: Take into account sample atom size (1st number ), oxygen atomic size, the probe-particle - metal tip length = `R_tip` (and where in _z_ the space if not `shift Z`).
- **Scale**: how big the image zoom is.
- **Center X** and **Center Y**: you can move the image center left-right and top-bottom, with these.
- **Contrast**: Adjustments of the black-white scale
- **GridA**: Size of grid for deflection visualization.
- **Render mode**: Several options for visualization:
    - Fz
    - dF
    - |F| residual 
    - deflection HSV
    - deflection checker
    - deflection grid
    - Fz + deflection grid
- **Auto-update**: Instantaneous change of images with parameters change
- **Animate**:
- **Show atoms**: Should position of atoms be visualized.
- **Center**: Should the atomic positions be centred to the image.
- **Shift Z**: Automatic shifting of atoms in _z_ direction.
## Probe params
- **Preset**: Several options for tip parameters 
    - (custom)
    - O
    - Xe
    - Cl
- **Q**: charge (works only, if atomic (projection of) charges are provided) in _e_.
- **Pz**: dipopole in _z_ direction (works only, if atomic (projection of) charges are provided) in _e*Angstrom_.
- **Qzz**: quadrupole in _z_ direction (works only, if atomic (projection of) charges are provided) in _e*Angstrom2_.
- **Rpp**: Probe-particle (PP) size 
- **Epp**: PP attractive energy minimum.
## Stiffness:
- **k_lat**: spring stiffness acting on PP in _x_ and _y_ dictions in ???? .
- **k_rad**: spring stiffness acting on PP in radial dictions in ???? .
- **R_tip**: length between PP centre and metal-tip apex
## F -> df:
- **Osc steps**: ???
- **dz**: integration step in _z_ direction
- **Amp**: peak-to-peak amplitude of the tip
## xyz molecule:
Several examples are prepared, but one can also upload own `xyz` file from his device. **Max of ~200 atoms!!**
### Geometry tools 
- **Shift Z->0**: All atoms to be shifted in _z_ so the highest atoms is at _z_=0.
- **Flatten Z**: All atoms's _z_ = 0
- **Align PCA**: 
##Atom LJ params (R,E)
### Params file
You can upload your own file
### table bellow:
| element Z | vdW atomic size | attractive energy minimum | visualisation color in hex |
# Thanks:
To Prokop Hapala!
