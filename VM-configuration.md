## Configuration
* Added Italian and Norwegian keyboard
* sudo apt-get update && sudo apt-get dist-upgrade
* sudo apt-get install cmake-curses-gui
* sudo apt-get install libboost-system-dev libboost-thread-dev  libboost-filesystem-dev  libboost-program-options-dev  libboost-iostreams1.65.

## Installing new software
* mkdir compilated && cd compilated

### laszip
wget -c https://github.com/LASzip/LASzip/releases/download/3.2.2/laszip-src-3.2.2.tar.g`
tar xzf laszip-src-3.2.2.tar.gz`
cd laszip-src-3.2.2/ && mkdir build && cd build`
; With ccmake it create conf file
make
sudo make install

### liblas
`wget -c http://download.osgeo.org/liblas/libLAS-1.8.1.tar.bz2`
`tar xjf libLAS-1.8.1.tar.bz2`
`cd libLAS-1.8.1/ && mkdir build && cd build`




