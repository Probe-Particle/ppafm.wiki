# Correction Loop

* `examples/CorrectionLoopGraphene` use GPU accelerated ppafm to iteratively improve the estimate of molecular geometry by comparing simulated AFM images with reference.
This is a work in progress.
Currently, modification of estimate geometry is random (Monte-Carlo), while later we plan to develop a more clever (e.g. Machine-Learned) heuristic for more efficient improvement.

## Contact:

Prokop Hapala

# ommitted KPFM approximations

## Overview

The KPFM (Kelvin Probe Force Microscopy) _flags_ and _key-words_ in the [**old ppafm/Master**](https://github.com/Probe-Particle/ppafm/tree/master_backup) part are only models, that were developed through [QMKPFM project](https://github.com/SINGROUP/KPFM_sim/wiki/QMKPFM). They are based on the equation (1) of [L. Gross et al. AFM and KPFM contrast PRB paper](https://journals.aps.org/prb/abstract/10.1103/PhysRevB.90.155455). It is also explained in [this video poster](https://youtu.be/hbAlABSMaRg) starting from 0:40.

This work **IS NOT** connected with Probe-Particle Model related KPFM technique published in [SCIENCE  374, pp. 863-867 (2021)](https://www.science.org/doi/abs/10.1126/science.abk1479).

## Key Words

The _key-words_ are connected only with the _z_-component of electrostatic field above the sample as suggested in [the PRB paper](https://journals.aps.org/prb/abstract/10.1103/PhysRevB.90.155455) and so, if you are considering the far-away scans, where your probe-particle is not relaxing, it should accurately capture the KPFM signal, but the exact point of measurements (last PP/last metal atom/C in case of CO?) is still unknown.
There are 3 connected _key-words_ in `params.ini` file, connected with this possible source of KPFM:
 - `KPFM` which allows for a calculation of the _z_-component of electrostatic field and it has four different parameters:
    > `'None'/True` - Don't/do calculate the _z_-component

    > `0.71` - sigma (FWHM) for the gaussian cloud for the density (as in classical electrostatic as explained in [Wiki main page](https://github.com/Probe-Particle/ppafm/wiki)) - normally 0.7 or 0.71

    > `0.0` - the _z_ shift with regards, to the final metal atom of the tip-base

    > `1.0` - just a rescale constant (no one knows... ).
 - `KPFM_O` - `Yes/No` - calculate the _z_-component of electrostatic field in the position of probe particle (PP).
 - `KPFM_C` - whether to calculate the _z_-component of electrostatic field of imaginary second PP (C in case of CO), it has 2 parameters:
    > `Yes/No`

    > `1.0` - then rescale between PP - (second PP) - Metal: if 1.0 - same angle as PP; if 0.0 - right under metal.

## Running

The KPFM suggestions/approximations, and therefore associated _key-words_ and _flags_ are important during these runs: 
 - `generateElFF.py`
 - `relaxed_scan.py`
 - `plot_results.py` : This script is always connected with flags.

Anyway, do not forget to create your LJ potential for the later 2 runs...

## Flags

For plotting the results, do not forget to use: `--KPFM` to plot the results connected with the _z_-component of electrostatic field. Optionally, you can also plot `--totalKPFM` flag, for summing the contributions from all important sights - PP, last metallic-tip-atom and imaginary second PP (if specified).

During the run of `relaxed_scan.py`  you can also add flag `--tipKPFM Mz`, where `Mz` is the _z_ of the sample highest metallic layer (just for rescale). For plotting these results use: `plot_results.py --tipKPFM` . This possible contributions is based on differences of _z_ position of PP - as explained in [this video poster](https://youtu.be/hbAlABSMaRg) (starting at 1:40).

Finally, the results are plotted with strange colour scales, since their exact interpretation is not clear at the moment.

## Contact:

mail to: ondrej(dot)krejci(at)aalto(dot)fi.