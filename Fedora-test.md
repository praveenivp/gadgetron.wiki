## Packages to install
```
sudo dnf groupinstall "Development Tools"
sudo dnf install lapack-devel openblas-devel cmake pugixml-devel fftw3-devel armadillo-devel hdf5-devel python3-devel rocksdb-devel libxml2-devel libxslt-devel gtest-devel gcc-c++ boost-devel ninja-build htop 
```

### no nlohmann-json3 package -> compiling from git

```
mkdir ~/Documents/packages && cd ~/Documents/packages
wget https://github.com/nlohmann/json/archive/refs/tags/v3.10.1.tar.gz
tar -xf  v3.10.1.tar.gz  && rm v3.10.1.tar.gz
mkdir json-3.10.1/build && cd json-3.10.1/build
cmake ..
make -j4
sudo make install
```

## Rest of the Python "stuff"
```
pip3 install \
  Cython \
  matplotlib \
  numpy \
  opencv_python \
  pydicom \
  Pillow \
  pyxb \
  scikit-image \
  scikit-learn \
  scipy \
  sympy \
  tk-tools \
  junitparser

pip3 install git+https://github.com/gadgetron/gadgetron-python.git
pip3 install git+https://github.com/gadgetron/gadgetron-python.git

```

#### skipping julia/CUDA/AI stuff

Boost
------------------------------------
It is better to download latest boost(jan-2022) and compile and install.
```
cd ~/Documents/packages
wget https://boostorg.jfrog.io/artifactory/main/release/1.78.0/source/boost_1_78_0.tar.gz
tar xvf ./boost_1_78_0.tar.gz
cd boost_1_78_0
./bootstrap.sh
sudo ./b2 --layout=versioned --build-type=complete address-model=64 install -j 20
```

## setup vscode :[link](https://code.visualstudio.com/docs/setup/linux#_rhel-fedora-and-centos-based-distributions)


## build gadgetron and its dep
```

```

ISMRMRD and Gadgetron
---------------------
**The steps may be executed as a regular user.**

* Environment variables for finding Matlab and DCMTK
    - `export MATLAB_ROOT=/usr/local/MATLAB/R2013a`
    - `export DCMTK_HOME=/usr/local/dcmtk/3.6.0`
* Create install directory
    - `mkdir ~/local`
* Switch GCC to 4.9.1
    - `scl enable devtoolset-7 bash`
* ISMRMRD
    - `git clone https://github.com/ismrmrd/ismrmrd.git`
    - `cd ismrmrd`
    - `mkdir build; cd build`
    - `cmake -D CMAKE_INSTALL_PREFIX=~/local -D CMAKE_PREFIX_PATH=~/local/ ../`
    - `make;make install`
* Gadgetron
    - `git clone https://github.com/gadgetron/gadgetron.git`
    - `cd gadgetron`
    - `mkdir build; cd build`
    - `cmake -D CMAKE_INSTALL_PREFIX=~/local -D CMAKE_PREFIX_PATH=~/local/ ../`
    - `make; make install`

Environment Variables
---------------------
The final step is to add/modify a few environment variables in your `~/.bashrc` file:

    export GADGETRON_HOME=/usr/local/gadgetron
    export ISMRMRD_HOME=/usr/local
    export PATH=$PATH:$GADGETRON_HOME/bin:$ISMRMRD_HOME/bin
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$GADGETRON_HOME/lib:$ISMRMRD_HOME/lib
