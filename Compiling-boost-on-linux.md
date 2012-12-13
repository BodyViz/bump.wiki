Compiling Boost is fairly automated. The only prerequisite is that you have gcc installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is /home/username/Programming/Libraries/boost-1.52.0-src
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run ./bootstrap.sh

### Compiling Static Boost (*.a's) - Preferred Method
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /home/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder

### Compiling Shared Boost (*.so's)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /home/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder
1. Add the $INSTALL_HOME to your $LD_LIBRARY_PATH to pick up the *.so's at runtime

You can use static or shared boost libs, totally up to you. I prefer static libs for boost to avoid having to set the $LD_LIBRARY_PATH.
