Compiling Boost is fairly automated on all platforms. Just pick your operating system and follow the steps and you should be good to go.

## Mac OS X
The only prerequisite is that you have gcc or Xcode installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is /Users/username/Programming/Libraries/boost-1.52.0-src
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run ./bootstrap.sh

### Compiling Static Boost (*.a's) - Preferred Method
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder

### Compiling Shared Boost (*.dylibs)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder

If you working on development of Bump with Xcode 4, you want to build Boost as a static set of libs. Otherwise you are going to have issues with the DYLD_LIBRARY_PATH when trying to run the examples and tests inside of Bump. If you are using Bump for development on another project, then the choice is yours.

## Windows
TODO

## Linux
TODO
