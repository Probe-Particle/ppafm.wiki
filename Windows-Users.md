# Installation:
on Windows 10:
First get [Anaconda](https://docs.anaconda.com/anaconda/install/windows/) with new conda environment:

`conda create –name pp_test`

`conda activate pp_test`

`conda install numpy matplotlib pywget`

`conda install -c msys2 libpython m2w64-toolchain m2w64-make`

Navigate to cpp folder and compile with the following command: `mingw32-make`

There still are few issues, we are working on them, but please do not hesitate to submit any issue through [Github/issues](https://github.com/ProkopHapala/ProbeParticleModel/issues), if you find some.

## Other ways of Installation:

* Installation on Windows should be possible using [minGW](http://www.mingw.org/).
* For Windows 10 users, there is an option of installing [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Full Linux running simultaneously with Win; it can be get from Microsoft Store). We suggest installing Ubuntu.

but it is not tested and covered in our documentation.

## Removing automatic recompilation:

One of the easiest way how to forbid automatic recompilation, which is/was problem for the minGW run in the past, is to:

Comment out (by `#` in the beginning of the line):

16th line: `cpp_utils.make( "PP"  )` of your copy of [core.py](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/core.py)

18th line: `cpp_utils.make("GU")` of your copy of [GridUtils.py](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/GridUtils.py)