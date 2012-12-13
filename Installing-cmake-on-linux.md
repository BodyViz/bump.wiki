If you don't have CMake 2.8+ installed on your system, you're going to need to compile CMake from source. Pretty straight forward though. Just follow the given steps.

### Compiling and Installing CMake
1. Download the unix/linux source for [CMake](http://www.cmake.org/cmake/resources/software.html).
1. Unarchive it to $CMAKE_HOME
 * A good example of $CMAKE_HOME is: /home/username/Programming/Tools/Cmake-2.8.10
1. Open up a terminal
1. cd into $CMAKE_HOME
1. ../bootstrap --qt-gui --qt-qmake=~/Programming/Libraries/qt-4.8.3/bin/qmake --prefix=~/Programming/Tools/cmake-2.8.10.2 --parallel=8
1. Type "./bootstrap"
1. Type "make -j 8"
1. Type "make install"

This installs the cmake binaries to the /usr/local directories. To make sure cmake and ccmake are installed properly, do the following:
* Open up a terminal
* Type "which cmake" (should point to /usr/local/bin/cmake)
* Type "which ccmake" (should point to /usr/local/bin/ccmake)
* Type "cmake --version" (should print cmake-2.8.10.2)
