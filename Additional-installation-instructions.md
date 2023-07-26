The main way of installing ppafm is described in the [Wiki main page](https://github.com/Probe-Particle/ppafm/wiki#installation--compilation) and [README](https://github.com/Probe-Particle/ppafm#installation). However, there are some alternative ways of running the code, and some additional factors you may need to consider on different platforms that are discussed here. (For example Windows PowerShell is often not working out of the box, therefore we suggest Docker, or Anaconda environment for easier setup.)

## Other installation options

### Docker container

[Docker](https://docs.docker.com/get-docker/) is a platform-independent way of running the code.

After installing Docker on your system, here are the steps to build and run the ppafm Docker container:

1. Clone the repository, navigate to the root of the repository that has the `Dockerfile`, and build the image. This can be done on the terminal/PowerShell by running

```bash
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
docker build -t ppafm:latest .
```
After the build, the original repository is no longer required, so you may delete it if you want.

2. Execute the container. On Linux and in Windows PowerShell:
```bash
docker run --rm -v ${PWD}:/exec ppafm:latest <ppafm command>
```

and in Windows CMD:
```bash
docker run --rm -v %CD%:/exec ppafm:latest <ppafm command>
```
Here `<ppafm command>` stands for any of the standard scripting commands in ppafm, such as `ppafm-generate-elff`, and you would replace the standard commands in the `run.sh` scripts for any of the examples with the docker command while running in the example folder.

### Anaconda
You can install `ppafm` in an [Anaconda](https://www.anaconda.com/) environment. (On Windows launch PowerSchell terminal from the Anaconda navigator). First (not necessary, but heavily suggested step) create a new environment
```
conda create -n ppafm python=3.11
```
You can substitute `ppafm` for whatever name you want for the environment, and choose your preferred version of Python. Next, activate the environment, and install ppafm:
```
conda activate ppafm # activation of the environment if created.
pip install ppafm
```
For GPU/GUI support, install with the additional dependencies:
```
conda install pyqt ocl-icd-system -c conda-forge
pip install ppafm[opencl]
```
**Note for Windows:** With MS _OpenCL™ and OpenGL® Compatibility Pack_ from the _MS Store_ only `pyqt` is needed, so the installation for working GUI looks on Win64 looks like this:
```
conda install pyqt -c conda-forge
pip install ppafm[opencl]
```

### Build from source

This installation is important only when you want to make changes of some parts, in that case please also check our [development wiki pages](https://github.com/Probe-Particle/ppafm/wiki/For-Developers). To compile the code from the source you need C++ compiler - Install dependencies:
* Linux/MacOS: Install `g++` and `make`. On Ubuntu, for example, `sudo apt install g++ make`. See [lower](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#notes-on-different-platforms) for additional instructions, if you have problems.
* Windows: Install Visual Studio Build Tools: https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022. Make sure to check the "Desktop development with C++" option during the installation. Launch the newly-installed `x64 Native Tools Command Prompt for VS 2022` and run the following commands inside this prompt.

Clone the repo and install with `pip`:
```
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
pip install .
```
Note: sometimes also `git` is not part of the PowerShell Windows distribution - can be obtained through `conda install git`.

## Notes on different platforms

### Linux
Installing the GPU version with pip according to the [README instructions](https://github.com/Probe-Particle/ppafm#install-gpu-gui) requires rights to install system packages. If you don't have sufficient rights, you can try using Anaconda instead (see above), which is entirely self-contained with PyQt5 support.

Note for `zsh` users: attempting to install the GPU version with `pip install ppafm[opencl]` does not work because `zsh` uses brackets for pattern matching. Do instead `pip install ppafm\[opencl\]`.

### MacOS
The basic installation should work without problems on Intel Macs, but for the more recent ARM Macs you need to have the build dependencies installed on your system (see above). Support for the GPU version [may vary](https://github.com/Probe-Particle/ppafm/wiki/PPAFM-GUI#macos-support).

**Building from source - additional instructions:**
The original `g++` compiler on MacOS terminal is of very low versions causing issues with compilation (e.g. `1.0d` is not recognized). If you do not have _sudo_ rights to update your system, please try to get new compiler through [anaconda](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#anaconda) or there used to be [homebrew](https://brew.sh/) without _sudo_ somewhere on the internet. Sometimes also [clang++](https://clang.llvm.org/) can be used instead of `g++` in the `Makefile`, but then do not push the update!

### Windows
Windows does not come with Python pre-installed, we suggest using [Anaconda](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#anaconda) as the primary way. There is also direct way through installing Python if you don't have it yet: https://www.python.org/downloads/windows/. Then open Command Prompt and install with `pip install ppafm[opencl]` as instructed. Windows may not have all of the paths configured right for Python user installations, so if any of the commands don't work correctly, you may have better success if you do the pip installation with administrative access (Command Prompt->right-click->Run as administrator).

**Building from source - additional instructions:**
If you do not have administrative rights, but want to edit the code on Windows, be prepared for problems. One of the approaches working on Win10, without possibility to install _MS Visual Studio_ executable is to go through Anaconda and get `g++` for Windows through e.g.:
```
conda install -c rnicolas mingw-w64-posix-msvcrt
``` 
and navigate to the [cpp folder](https://github.com/Probe-Particle/ppafm/tree/main/ppafm/cpp) where one can have run following commands:
```
g++ -fPIC -U__STRICT_ANSI__ -std=c++11 -O2 -mtune=native -c ProbeParticle.cpp -o ProbeParticle.o
g++ -shared c-U__STRICT_ANSI__ ProbeParticle.o -o ProbeParticle_lib.dll
g++ -fPIC -U__STRICT_ANSI__ -std=c++11 -O2 -mtune=native -c GridUtils.cpp -o GridUtils.o
g++ -shared -U__STRICT_ANSI__ GridUtils.o -o GridUtils_lib.dll
```
instead of make, which is not working right. Remember to recompile your C++ code, if you are making changes in that part. 
### Issues
If you run into problems, which cannot be solved in any way described on this page, please contact us through [Issues](https://github.com/Probe-Particle/ppafm/issues).