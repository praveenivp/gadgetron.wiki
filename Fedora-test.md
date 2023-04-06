## Packages to install
```
sudo dnf -y update
sudo dnf -y groupinstall "Development Tools"
sudo dnf -y install lapack-devel openblas-devel cmake pugixml-devel fftw3-devel armadillo-devel hdf5-devel python3-devel rocksdb-devel libxml2-devel wget libxslt-devel gtest-devel gcc-c++ ninja-build  dcmtk-devel htop ninja-build nano range-v3-devel boost-devel libcurl-devel gmock-devel 
```

### no nlohmann-json3 package -> compiling from git

```
mkdir ~/Documents/packages && cd ~/Documents/packages
wget https://github.com/nlohmann/json/archive/refs/tags/v3.10.1.tar.gz
tar -xf  v3.10.1.tar.gz  && rm v3.10.1.tar.gz
mkdir json-3.10.1/build && cd json-3.10.1/build
cmake -GNinja ..
ninja
sudo ninja install
```

### no rangev3 lib

```
cd ~/Documents/packages
wget https://github.com/HowardHinnant/date/archive/refs/tags/v3.0.1.tar.gz
tar -xf  v3.0.1.tar.gz && rm v3.0.1.tar.gz
mkdir range-v3-0.11.0/build && cd range-v3-0.11.0/build
cmake -GNinja ..
ninja
sudo ninja install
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
It is better to download latest boost(jan-2022) and compile and install. `dnf install boost-devel` didn't work.
```
cd ~/Documents/packages
wget https://boostorg.jfrog.io/artifactory/main/release/1.78.0/source/boost_1_78_0.tar.gz
tar -xf ./boost_1_78_0.tar.gz
cd boost_1_78_0
./bootstrap.sh
sudo ./b2 --layout=versioned --build-type=complete address-model=64 install -j 20
```

## build gadgetron and its dep
* ISMRMRD and others
```
wget https://github.com/ismrmrd/ismrmrd/archive/refs/tags/v1.13.4.tar.gz
tar -xf v1.13.4.tar.gz
cd ismrmrd-1.13.4/
mkdir build && cd build
cmake -GNinja .. && ninja && sudo ninja install

```
* Gadgetron
```
cd ~/Documents/packages/gadgetron
mkdir build && cd build
cmake -GNinja ..
ninja
sudo ninja install
```


#### bad files in gadgetorn source (4.1) while compiling with gcc12
```
inlcude <limits.h> in some file in core/io/from_string.h
/install_packages/gadgetron-4.1/gadgets/dicom/DicomFinishGadget.h:24 -> macros to #include<cstdio>
/install_packages/gadgetron-4.1/gadgets/dicom/dicom_ismrmrd_utility.h: same here
/install_packages/gadgetron-4.1/apps/gadgetron/paths.cpp  missing #include<memory>


in Types.h <boost/optional/optional_io.hpp> //one test compilration fails


```


### bart
```
sudo dnf install atlas-devel
cd ~/Documents/packages
git clone https://github.com/mrirecon/bart
cd bart 
make
```
## setup vscode :[link](https://code.visualstudio.com/docs/setup/linux#_rhel-fedora-and-centos-based-distributions)

My Environment Variables
---------------------
The final step is to add/modify a few environment variables in your `~/.bashrc` file:
```
#alias for spiral_data 
alias Siemens2ismrmrd='siemens_to_ismrmrd -m ~/Documents/packages/SpiralRecoGadget/parameter_maps/IsmrmrdParameterMap_peSpiral_VE11E.xml -x ~/Documents/packages/SpiralRecoGadget/parameter_maps/Ism>

# paths for ismrmrd and gadgetron
export GADGETRON_HOME=/usr/local/gadgetron
export ISMRMRD_HOME=/usr/local
export PATH=$PATH:$GADGETRON_HOME/bin:$ISMRMRD_HOME/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$GADGETRON_HOME/lib:$ISMRMRD_HOME/lib

#BART
export TOOLBOX_PATH=/home/gadgetron/Documents/packages/bar
export PATH=$TOOLBOX_PATH:$PATH

```
## sshd config for connecting with old windows(Syngo)
Add first two lines before the `Include` line to enable old protocol(Security Risk!). More Info [here](https://unix.stackexchange.com/questions/679451/sshd-no-hostkey-alg-fixed-but-still-confused)
```
HostKeyAlgorithms +ssh-rsa
PubkeyAcceptedKeyTypes +ssh-rsa

# To modify the system-wide sshd configuration, create a  *.conf  file under
#  /etc/ssh/sshd_config.d/  which will be automatically included below
Include /etc/ssh/sshd_config.d/*.conf
```