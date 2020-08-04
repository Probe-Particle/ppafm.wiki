# Installation

By default, the _C++_ compiler (`g++`) of MAC OS is an old version, which cannot read numbers like `1.0d`. The most comfortable way to avoid compilation problems is to install newer _C++_ compiler. We have good experience with compiler within [HOMEBREW](https://brew.sh/) package -- if you install _homebrew_ (optionally [try this](https://github.com/ProkopHapala/ProbeParticleModel/wiki/MAC-users#homebrew-without-sudo), if you don't have administrator rights); change your `g++` compiler for `g++-10` (beware the version number can change, depending on your OS, _homebrew_ update ...) or `clang++` compilers in first two lines of your personal copy of [makefile](https://github.com/ProkopHapala/ProbeParticleModel/blob/master/cpp/Makefile). You can always check what is the version of your compiler by: `YOUR_COMPILER --version` and from where it is run by: `which YOUR_COMPILER`. `g++` version should be >= 5, `clang++` should be >=10 . 

### Homebrew without sudo:

https://gist.github.com/skyl/36563a5be809e54dc139

Download, copy to your Home directory and change the absolute path of the **YOUR_HOME** directory in the _install.rb_ script.

Go to Home directory in terminal and run:

`mkdir usr/`

`chmod +x ./install.rb`

`./install.rb`

`export PATH=$PATH:PATH_TO_YOUR_HOME/usr/local/bin` (Change the PATH_TO_YOUR_HOME with your real **YOUR_HOME** path)

put it also into your `~/.zshrc` or `~/.bashrc`.