# Under development

## Installation:

* Installation on Windows should be possible using [minGW](http://www.mingw.org/).
* For Windows 10 users, there is an option of installing [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Full Linux running simultaneously with Win; it can be get from Microsoft Store). We suggest installing Ubuntu.

but it is not tested and covered in our documentation. We will work on covering in near future.

Cheers

## Removing automatic recompilation:

One of the easiest way how to forbid automatic recompilation is to:

Comment out (by `#` in the beginning of the line):

16th line: `cpp_utils.make( "PP"  )` of your copy of [core.py](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/core.py)

18th line: `cpp_utils.make("GU")` of your copy of [GridUtils.py](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/GridUtils.py)