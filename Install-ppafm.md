# Using pip
The standard way of installing ppafm is to use `pip`:

```bash
pip install ppafm
```
This should install the package and all its dependencies.
The approach should work in most cases on all platforms. If you run into problems on MAC, skip to [here](https://github.com/Probe-Particle/ppafm/wiki/Install-ppafm#mac).

## Enable GPU/GUI support
The `ppafm-gui` application requires additional Python dependencies.
These dependencies should be installed automatically when you install the `ppafm` package with the `opencl` option:

```bash
pip install ppafm[opencl]
```

On Linux systems (tested on Ubuntu), you also need to install PyQt5.

```bash
sudo apt install python3-pyqt5
```

Additionally, an OpenCL Installable Client Driver (ICD) for your compute device is required.
On Ubuntu:
* Nvidia GPU: comes with the standard Nvidia driver (nvidia-driver-xxx)
* AMD GPU: `sudo apt install mesa-opencl-icd` (May not work on all AMD devices, see the [Pro drivers](https://www.amd.com/en/support/kb/faq/amdgpu-installation))
* Intel HD Graphics: `sudo apt install intel-opencl-icd`
* CPU: `sudo apt install pocl-opencl-icd`


# Using Anaconda
You can install `ppafm` with [Anaconda](https://www.anaconda.com/).
For that, we highly recommend creating a dedicated environment:
```
conda create -n ppafm python=3.11
```
You can optionally modify the environment name (`ppafm`) and Python version (`3.11`).

Next, activate the environment, and install ppafm:
```
conda activate ppafm # activation of the environment if created.
pip install ppafm
```
For GPU/GUI support, install with the additional dependencies:
```
conda install pyqt ocl-icd-system -c conda-forge
pip install ppafm[opencl]
```
**Note for Windows:** With Microsoft _OpenCL™ and OpenGL® Compatibility Pack_ from the _Microsoft Store_ only `pyqt` is needed, so the installation looks like this:
```
conda install pyqt -c conda-forge
pip install ppafm[opencl]
```

## MAC

As for August 2026, the only known way, how to run ppafm on the Apple M platform is through conda, with the current `environment.yml` file:
```
name: ppafm-mac

channels:
  - conda-forge

dependencies:
  - clangxx_osx-arm64=22.1.8 # clang++-22 necessary for comlilation on MAC
  - llvm-openmp=22.1.8 # clang++-22 necessary for comlilation on MAC
  - make=4.4.1
  - python=3.12.13
  - numpy=2.4.6
  - scipy=1.17.1
  - matplotlib=3.10.9
  - tomli=2.4.1
  - pyopencl=2026.1.1
  - ocl_icd_wrapper_apple=1.0.0
  - pip=26.1.2
  - pip:
    - pyqt5
    - reikna
```
Then follow this procedure, including :
```
conda env create --file environment.yml
conda activate ppafm-max
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
pip install . -e
```
While this install the python libraries, the C++ libraries needs to be compiled. This needs to change the 
```
cd ppafm/cpp
nano Makefile # or use whichever preferred editor
```
Change the `g++` compilers on lines 1 and 2 to `clang++-22` and then compile the C++ libraries by:
```
make all
```
Check if everything is working by trying `ppafm-generate-ljff`. Which should end with an error message of missing input file (rather than non-compiled libraries, which leads to wrong compilation).

This make the all CPU/C++ and python code working. If you want to use the OpenCL version running or want to use the GUI, you need to change the path in the OCL library, starting from the last point:
```
cd ../ocl/cl
pwd
nano FF.cl # or use whichever preferred editor
```
And add the full way from the pwd command to the ["splines.cl"](https://github.com/Probe-Particle/ppafm/blob/f37a09bb4fcab8e2e2ac8c36dd3f2d9d901abd06/ppafm/ocl/cl/FF.cl#L15) . Check if everything is working by trying `ppafm-gui`.

# Using Docker

[Docker](https://docs.docker.com/get-docker/) allows packaging an application and its dependencies in a virtual container that can run on different operating systems.

After installing Docker on your system, here are the steps to build and run the ppafm Docker container:

1. Clone the repository, navigate to the root of the repository that has the `Dockerfile`, and build the image. This can be done on the terminal/PowerShell by running

```bash
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
docker build -t ppafm:latest .
```
After the build, the original repository is no longer required, so you may delete it if desired.

2. Execute the container.
On Linux and in Windows PowerShell:
```bash
docker run --rm -v ${PWD}:/exec ppafm:latest <ppafm command>
```

On Windows CMD:
```bash
docker run --rm -v %CD%:/exec ppafm:latest <ppafm command>
```
Here `<ppafm command>` stands for any of the standard scripting commands in ppafm, such as `ppafm-generate-elff`, and you would replace the standard commands in the `run.sh` scripts for any of the examples with the docker command while running in the example folder.



# Building `ppafm` from the source

This type of installation is handy for development, in that case, please also check our [development wiki pages](https://github.com/Probe-Particle/ppafm/wiki/For-Developers).
To compile the code from the source you need a C++ compiler - Install dependencies:
* Linux/MacOS: Install `g++` and `make`. On Ubuntu, for example, `sudo apt install g++ make`. See [lower](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#notes-on-different-platforms) for additional instructions, if you have problems.

* Windows: Install Visual Studio Build Tools: https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022. Make sure to check the "Desktop development with C++" option during the installation. Launch the newly-installed `x64 Native Tools Command Prompt for VS 2022` and run the following commands inside this prompt.

Clone the repo and install with `pip`:
```
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
pip install .
```
Note: sometimes also `git` is not part of the PowerShell Windows distribution - can be obtained through `conda install git`.

# Notes on different platforms

## Linux

Some linux distributions like ubuntu recently started to limit global usage of `pip`, and force you to create virtual environment by this meassage:

```
Desktop:~/git/ppafm/$ pip install ppafm
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
    
    If you wish to install a non-Debian-packaged Python package,
    create a virtual environment using python3 -m venv path/to/venv.
    Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
    sure you have python3-full installed.
    
    If you wish to install a non-Debian packaged Python application,
    it may be easiest to use pipx install xyz, which will manage a
    virtual environment for you. Make sure you have pipx installed.
    
    See /usr/share/doc/python3.11/README.venv for more information.

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.
```

To resolve this problem you have to create and use new environment with these two commands:
* `python3 -m venv /home/prokop/venvs/ppafm`
* `source ~/venvs/ppafm/bin/activate` 
then follow with the installation as above:
```
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
pip install .
```

Installing the GPU version with pip according to the [README instructions](https://github.com/Probe-Particle/ppafm#install-gpu-gui) requires rights to install system packages. If you don't have sufficient rights, you can try using Anaconda instead (see above), which is entirely self-contained with PyQt5 support.

Note for `zsh` users: attempting to install the GPU version with `pip install ppafm[opencl]` does not work because `zsh` uses brackets for pattern matching. Do instead `pip install ppafm\[opencl\]`.

## MacOS

The basic installation should work without problems on Intel MACs.
However, for the more recent ARM processors you need to have the build dependencies installed on your system (see above).
Support for the GPU version [is not guaranteed](https://github.com/Probe-Particle/ppafm/wiki/PPAFM-GUI#macos-support).

**Building from the source - additional instructions:**
If the original `g++` compiler doesn't compile the code (e.g. `1.0d` is not recognized) - consider updating it.
If you do not have _sudo_ rights to update your system, please try to get a new compiler through [anaconda](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#anaconda) or through [homebrew](https://brew.sh/).
You might also use [this script](https://gist.github.com/skyl/36563a5be809e54dc139) to install Homebrew with no sudo rights.

## Windows

Windows does not come with Python pre-installed, we suggest using [Anaconda](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#anaconda) as the primary way.
There is also a direct way through installing Python if you don't have it yet: https://www.python.org/downloads/windows/. Then open Command Prompt and install with `pip install ppafm[opencl]` as instructed.
Windows may not have all of the paths configured right for Python user installations, so if any of the commands don't work correctly, you may have better success if you do the pip installation with administrative access (Command Prompt->right-click->Run as administrator).

**Building from the source - additional instructions:**
If you do not have administrative rights but want to edit the code on Windows, be prepared for problems. One of the approaches working on Win10, without the possibility to install _MS Visual Studio_ executable, is to go through Anaconda and get `g++` for Windows through e.g.:
```
conda install -c rnicolas mingw-w64-posix-msvcrt
``` 
and navigate to the [cpp folder](https://github.com/Probe-Particle/ppafm/tree/main/ppafm/cpp) where one can have run following commands:
```
g++ -fPIC -std=c++11 -O2 -mtune=native -fopenmp -c ProbeParticle.cpp -o ProbeParticle.o
g++ -shared -fopenmp ProbeParticle.o -o ProbeParticle_lib.dll
g++ -fPIC -std=c++11 -O2 -mtune=native -fopenmp -c GridUtils.cpp -o GridUtils.o
g++ -shared -fopenmp GridUtils.o -o GridUtils_lib.dll
g++ -fPIC -std=c++11 -O2 -mtune=native -fopenmp -c fitting.cpp -o fitting.o
g++ -shared -fopenmp fitting.o -o fitting_lib.dll
g++ -fPIC -std=c++11 -O2 -mtune=native -fopenmp -c fitSpline.cpp -o fitSpline.o
g++ -shared -fopenmp fitSpline.o -o fitSpline_lib.dll   
```
instead of make, which is not working right. Remember to recompile your C++ code, if you are making changes in that part. 

# OpenMP

The CPU version of the code currently use [OpenMP](https://en.wikipedia.org/wiki/OpenMP) parallelization by default as we assume it is widely supported by all platforms, but the code can still work easily without OpenMP. You can set the amount of (logical) CPU cores available for the OpenMP run `ncores` through:
```
export OMP_NUM_THREADS=ncores
```
Unfornatunely there is no robust mechanism how to detect failure of OpenMP on your system and disable it automatically. If you encounter OpenMP related problem please do following steps:

1. Remove `-fopenmp` from `CPPFLAGS` in `/ppafm/cpp/Makefile` (this line: `CPPFLAGS= -fPIC -std=c++11 -O2 -mtune=native -fopenmp`)
2. Modify [this line](https://github.com/Probe-Particle/ppafm/blob/c262867f7d829528f476457478a24dcc3dea97e6/ppafm/HighLevel.py#L152) in function `perform_relaxation()` in `/ppafm/HighLevel.py` so that it use `relaxedScan3D()` rather than `relaxedScan3D_omp()` 
3. In case OpenMP header files are not installed on your seesem you may need to remove `#include <omp.h>` from `/ppafm/cpp/Grid.h` and `/ppafm/cpp/ProbeParticle.cpp` and eventually all mention of `omp_*` function calls in these files.

# Issues

If you run into problems, which cannot be solved in any way described on this page, please contact us through [Issues](https://github.com/Probe-Particle/ppafm/issues).