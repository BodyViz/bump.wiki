Compiling Boost is fairly automated. The only prerequisite for these instructions is that you have Visual Studio installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is C:\libraries\boost-1.52.0-src
1. Open up a terminal (run->cmd)
1. cd to $BOOST_HOME\tools\build\v2
1. Run bootstrap.bat
1. Run b2 install --prefix=$PREFIX
 * A good example of $BOOST_HOME is C:\libraries\boost-build-1.52.0
1. Add $PREFIX\bin to your $PATH environment variable

### Compiling Static Boost (*.lib)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "b2 --stagedir=$INSTALL_HOME toolset=msvc variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is C:\libraries\boost-1.52.0
1. Create a new folder $INSTALL_HOME\include
1. Copy the $BOOST_HOME\boost folder into the $INSTALL_HOME\include folder

### Compiling Shared Boost (*.lib and *.dll)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "b2 --stagedir=$INSTALL_HOME toolset=msvc variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is C:\libraries\boost-1.52.0
1. Create a new folder $INSTALL_HOME\include
1. Copy the $BOOST_HOME\boost folder into the $INSTALL_HOME\include folder
1. Add $INSTALL_HOME\bin to your $PATH environment variable to pick up the dlls at runtime

Using either static or shared Boost libs is entirely your choice. I personally prefer to compile Boost as static libs, but again, the choice is yours.