# Installation:
on Windows 10:
First get [Anaconda](https://docs.anaconda.com/anaconda/install/windows/) with new _conda_ environment. Then download the code from github to your computer. (Probably the easiest way is through the [main page](https://github.com/ProkopHapala/ProbeParticleModel), right bottom **code** button and **download ZIP**, then unzip.) Now use the _conda_ environment:

`conda create –-name pp_test`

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

### List of known issues
(as for beginning 2020 -- for future developers)

Issues:

·         Wget:

o   Install pywget and download the file through Python.

o   Requires converting the run.sh scripts to python to use import wget. Then it makes it easy to distribute through PyPi

·         Make:

o   Running GnuMake on Windows is challenging.

o   Installing “make” through conda (m2w64-make) allows the user to then compile using “mingw32-make” (rather than “make”).

o   A better way would be to map “mingw32-make” to “make” in Windows, avoiding the need to precompile and just run the examples immediately.

