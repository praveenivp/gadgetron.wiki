```

Bootstrap:docker
From: nvidia/cuda:12.3.2-devel-ubuntu22.04

%pre
    echo "This is a scriptlet that will be executed on the host, as root before"
%post
    export DEBIAN_FRONTEND="noninteractive"
    apt update
    #set environment locale
    apt install -y locales && localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
    apt install -y pkg-config build-essential
    apt install -y git libomp-dev libblas-dev liblapack-dev liblapacke-dev cmake libpugixml-dev libfftw3-dev \
                 libarmadillo-dev libhdf5-dev python3-dev python3-pip librocksdb-dev libxml2-dev wget libxslt1-dev \
                 libgtest-dev libgmock-dev g++ ninja-build htop nano libboost-dev libcurl4-openssl-dev
    apt install -y libpng-dev libopenblas-dev gfortran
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

    cd /packages
    wget https://github.com/mrirecon/bart/archive/refs/tags/v0.9.00.tar.gz  -O bart.tar.gz
    tar -xf bart.tar.gz
    cd bart-0.9.00
    CUDA_BASE=/usr/local/cuda CUDA=1 make -j$(nproc)


    cd /packages
    python3 -m venv /venv_gadgetron
     . venv_gadgetron/bin/activate
     pip install gadgetron
     export GIT_LFS_SKIP_SMUDGE=1
     pip install git+https://github.com/btasdelen/ismrmrdviewer.git

%environment
        ENV LANG en_US.UTF-8
        ENV LC_ALL en_US.UTF-8
        # paths for ismrmrd and gadgetron
        export GADGETRON_HOME=/usr/local/gadgetron
        export ISMRMRD_HOME=/usr/local
        export PATH=$PATH:$GADGETRON_HOME/bin:$ISMRMRD_HOME/bin
        export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$GADGETRON_HOME/lib:$ISMRMRD_HOME/lib

        #BART
        export TOOLBOX_PATH=/home/gadgetron/Documents/packages/bar
        export PATH=$TOOLBOX_PATH:$PATH

%runscript
   . /packages/venv_gadgetron/bin/activate
   gadgetron

%help
    It is a gadgetron container. all the sources are in /packages/. make sure to activate venv for python support 

```