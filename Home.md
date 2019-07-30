# Kautham 4.0.0 Installation
```shell
$ sudo apt install gcc g++ git cmake build-essential
$ sudo apt-get install libompl-dev libsoqt4-dev libcoin80-dev cmake libboost-system-dev libboost-serialization-dev libboost-thread-dev libfcl-dev libassimp-dev  libarmadillo-dev libode-dev libpugixml-dev libeigen3-dev   freeglut3-dev
$ mkdir kautham_installation
$ cd mkdir kautham_installation

$  hg clone https://bitbucket.org/Coin3D/coin coin
$  cmake -Hcoin -Bcoin_build -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=Release -DCOIN_BUILD_DOCUMENTATION=OFF
$  cmake --build coin_build --target all --config Release -- -j4
$  cmake --build coin_build --target install --config Release -- -j4

$  hg clone https://bitbucket.org/Coin3D/soqt soqt
$  cmake -Hsoqt -Bsoqt_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PREFIX_PATH="/usr/local" -DSOQT_BUILD_DOCUMENTATION=OFF
$  cmake --build soqt_build --target all --config Release -- -j4
$  cmake --build soqt_build --target install --config Release -- -j4
```
1.  download gsl from http://mirror.rasanegar.com/gnu/gsl/ and download gsl-latest.tar.gz
2.  unzip folder in kautham_installation folder and execute commands as follows
```shell
$ cd gsl-latest
$ mkdir gsl_build
$ cd gsl_build
$ sudo ../configure && make && make install

$ git clone https://github.com/iocroblab/kautham.git kautham
$ cd kautham
$ mkdir build
$ cd build
$ cmake ../      
$ make
$ sudo make install
```