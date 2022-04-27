# Overview:

The KPFM (Kelvin Probe Force Microscopy) _flags_ and _key-words_ in the **PPM/Master** part are only models, that were developed through [QMKPFM project](https://github.com/SINGROUP/KPFM_sim/wiki/QMKPFM). They are based on the equation (1) of [L. Gross et al. AFM and KPFM contrast PRB paper](https://journals.aps.org/prb/abstract/10.1103/PhysRevB.90.155455).

# Key Words

The _key-words_ are connected only with the _z_-component of electrostatic field above the sample as suggested in [the PRB paper](https://journals.aps.org/prb/abstract/10.1103/PhysRevB.90.155455) and so, if you are considering the far-away scans, where your probe-particle is not relaxing, it should accurately capture the KPFM signal, but the exact point of measurements (last PP/last metal atom/C in case of CO?) is still unknown.
There are 3 connected _key-words_ in `params.ini` file, connected with this possible source of KPFM:
 - `KPFM` which allows for a calculation of the _z_-component of electrostatic field and it has four different parameters:
    > `'None'/True` - Don't/do calculate the _z_-component

    > `0.71` - sigma (FWHM) for the gaussian cloud for the density (as in classical electrostatic as explained in Wiki) - normally 0.7 or 0.71

    > `0.0` - the _z_ shift with regards, to the final metal atom of the tip-base

    > `1.0` - just a rescale constant (no one knows... ).
 - `KPFM_C`