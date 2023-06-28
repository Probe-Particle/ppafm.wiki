The main way of installing ppafm is described in the [README](https://github.com/Probe-Particle/ppafm#installation). However, there are some alternative ways of running the code, and some additional factors you may need to consider on different platforms that are discussed here.

NOTE: at the moment the PyPI packages only contain the source distribution, and not the wheels, which means that you need to have the build dependencies installed on your system when installing with pip, [see below](https://github.com/Probe-Particle/ppafm/wiki/Additional-installation-instructions#build-from-source). This is currently being worked on: [issue #106](https://github.com/Probe-Particle/ppafm/issues/106).

## Other installation options

### Docker container

[Docker](https://docs.docker.com/get-docker/) is a platform-independent way of running the code.

After installing Docker on your system, here are the steps to build and run the ppafm Docker container:

1. Build the image.

```bash
$ docker build -t ppafm:latest .
```
2. Execute the container.

```bash
$ docker run --rm -it -v ${PWD}:/exec ppafm:latest <ppafm command>
```
Here `<ppafm command>` stands for any of the standard scripting commands in ppafm, such as `ppafm-generate-elff`.

### Anaconda
You can install `ppafm` in an [Anaconda](https://www.anaconda.com/) environment. First create a new environment
```
conda create -n ppafm python=3.11
```
You can substitute `ppafm` for whatever name you want for the environment, and choose your preferred version of Python. Next, activate the environment, and install ppafm:
```
conda activate ppafm
pip install ppafm
```
For GPU/GUI support, install with the additional dependencies:
```
conda install pyqt ocl-icd-system -c conda-forge
pip install ppafm[opencl]
```

### Build from source

Install dependencies:
* Linux/MacOS: Install `g++` and `make`. On Ubuntu, for example, `sudo apt install g++ make`.
* Windows: Install Visual Studio Build Tools: https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022. Make sure to check the "Desktop development with C++" option during the installation. Launch the newly-installed `x64 Native Tools Command Prompt for VS 2022` and run the following commands inside this prompt.

Clone the repo and install with `pip`:
```
git clone https://github.com/Probe-Particle/ppafm.git
cd ppafm
pip install .
```

## Notes on different platforms

### Linux
Installing the GPU version with pip according to the [README instructions](https://github.com/Probe-Particle/ppafm#install-gpu-gui) requires rights to install system packages. If you don't have sufficient rights, you can try using Anaconda instead (see above), which is entirely self-contained with PyQt5 support.

### MacOS
The basic installation should work without problems, but support for the GPU version [may vary](https://github.com/Probe-Particle/ppafm/wiki/PPAFM-GUI#macos-support).

### Windows
Windows does not come with Python pre-installed, so first install Python if you don't have it yet: https://www.python.org/downloads/windows/. Then open Command Prompt and install with `pip install ppafm[opencl]` as instructed. Windows may not have all of the paths configured right for Python user installations, so if any of the commands don't work correctly, you may have better success if you do the pip installation with administrative access (Command Prompt->right-click->Run as administrator).
