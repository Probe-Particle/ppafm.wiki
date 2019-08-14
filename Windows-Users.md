# TO BE DONE SOON

## Installation:

Installation on Windows should be also possible using `minGW`, but it is not tested and covered in our documentation. We will work on covering in near future.

Cheers

## Removing automatic recompilation:

One of the easiest way how to forbid automatic recompilation is to:

Comment out (by `#` in the beginning of the line):

16th line: `cpp_utils.make( "PP"  )` of your copy of [core.py](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/core.py)

18th line: `cpp_utils.make("GU")` of your copy of [GridUtils.py](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/pyProbeParticle/GridUtils.py)