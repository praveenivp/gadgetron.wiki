## apptainer recipe
need locale, env,ismrmrdviewer
```
Bootstrap: docker
From: debian:bookworm

%pre
    echo "This is a scriptlet that will be executed on the host, as root before"
    echo "the container has been bootstrapped. This section is not commonly used."

%post
    apt update
    #set environment locale
    apt install -y locales && localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
    apt install -y pkg-config build-essential 
    apt install -y git libomp-dev libblas-dev liblapack-dev liblapacke-dev cmake libpugixml-dev libfftw3-dev libarmadillo-dev libhdf5-dev python3-dev python3-pip librocksdb-dev libxml2-dev wget libxslt1-dev libgtest-dev libgmock-dev g++ ninja-build htop nano libboost-dev libcurl4-openssl-dev

    apt install -y librange-v3-dev libboost-all-dev nlohmann-json3-dev libismrmrd-dev 
    apt install -y python3-pip python3-full golang
    apt install -y python3-matplotlib python3-numpy python3-pydicom python3-scipy python3-sympy python3-tk

    mkdir -p /packages && cd /packages

    #install datelib
    wget https://github.com/HowardHinnant/date/archive/refs/tags/v3.0.1.tar.gz -O libdate.tar.gz
    tar -xf libdate.tar.gz
    cp -r date-3.0.1/include/* /usr/include/

    #install newer ismrmrd
    wget https://github.com/ismrmrd/ismrmrd/archive/refs/tags/v1.13.7.tar.gz -O ismrmrd.tar.gz
    tar -xf ismrmrd.tar.gz
    cd ismrmrd-1.13.7 && mkdir build && cd build
    cmake -GNinja -DCMAKE_BUILD_TYPE=Release ..
    ninja
    ninja install



    cd /packages
 #   python3 -m venv /venv
    #source /venv/bin/activate
  #  pip3 install git+https://github.com/ismrmrd/ismrmrdviewer.git



    cd /packages
    git clone https://github.com/praveenivp/gadgetron.git
    cd gadgetron/ && mkdir build && cd build/
    cmake -GNinja -DCMAKE_BUILD_TYPE=Release ..
    ninja
    ninja install


    cd /packages
    wget https://github.com/ismrmrd/siemens_to_ismrmrd/archive/refs/tags/v1.2.11.tar.gz -O siemens_ismrmrd.tar.gz
    tar -xf siemens_ismrmrd.tar.gz
    cd siemens_to_ismrmrd-1.2.11  && mkdir build && cd build
    cmake -GNinja -DCMAKE_BUILD_TYPE=Release ..
    ninja
    ninja install

    cd /packages
    git clone https://github.com/ismrmrd/mrd-storage-server.git
    cd mrd-storage-server
    go build
    cp mrd-storage-server /usr/local/bin


%environment
    LUKE=goodguy
    VADER=badguy
    HAN=someguy

%help
    This is a text file to be displayed with the run-help command.

```

locale
```
ENV LANG en_US.UTF-8
ENV LC_ALL en_US.UTF-8```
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