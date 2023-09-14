## bash history
need cleanup!!
```
#install vm guest addition
cd /media/cdrom0   
bash autorun.sh 

#install basics
sudo apt update
sudo apt install build-essential 
sudo apt install git libomp-dev pkgconfig libblas-dev liblapack-dev cmake libpugixml-dev libfftw3-dev libarmadillo-dev libhdf5-dev python3-dev python3-pip librocksdb-dev libxml2-dev wget libxslt1-dev libgtest-dev libgmock-dev g++ ninja-build htop nano libboost-dev libcurl4-openssl-dev

# vscode
sudo apt install flatpak
sudo apt install gnupg2 software-properties-common apt-transport-https curl
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install flathub com.visualstudio.code
flatpak run com.visualstudio.code

# other gadgetron dep
   41  sudo apt install librange-v3-dev libboost-all-dev nlohmann-json3-dev libismrmrd-dev 
   51  sudo apt install python3-pip
   56  sudo apt install python3-Cython python3-matplotlib python3-numpy python3-opencv-python-headless python3-pydicom python3-Pillow python3-pyxb python3-scikit-image python3-scikit-learn python3-scipy python3-sympy python3-tk
   58  sudo apt install python3-matplotlib python3-numpy python3-pydicom python3-scipy python3-sympy python3-tk


   66  mkdir -p packages
   67  cd packages/
   70  git clone https://github.com/praveenivp/gadgetron.git
   71  cd gadgetron/ && mkdir build && cd build/
```

### undocumented steps
- copying date library header: cp include\date \usr\local\include
- compiling mrd-server : `sudo apt install golang && go build && cp mrd-server \usr\local\bin`
- https://github.com/ismrmrd/siemens_to_ismrmrd.git
-create venev forpython3 : `python3 -m venv \path\to\venv`
- pip3 install git+https://github.com/ismrmrd/ismrmrdviewer.git
- compiling BART 

### oneapi is just pain ended up using LLVM's libomp-dev
```
#get oneapi
   84  wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB | gpg --dearmor | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null
   85  echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
   86  sudo apt update
  157  sudo apt install intel-oneapi-mkl-devel
   93  source /opt/intel/oneapi/mkl/2023.2.0/env/vars.sh 
  118  cmake -GNinja ..

```