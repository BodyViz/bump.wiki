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

### Compiling Static Boost (*.lib's) - Preferred Method
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "b2 --stagedir=$INSTALL_HOME toolset=msvc variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is C:\libraries\boost-1.52.0
1. Create a new folder $INSTALL_HOME\include
1. Copy the $BOOST_HOME\boost folder into the $INSTALL_HOME\include folder

### Compiling Shared Boost (*.lib's and *.dll's)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "b2 --stagedir=$INSTALL_HOME toolset=msvc variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is C:\libraries\boost-1.52.0
1. Create a new folder $INSTALL_HOME\include
1. Copy the $BOOST_HOME\boost folder into the $INSTALL_HOME\include folder
1. Add $INSTALL_HOME\bin to your $PATH environment variable to pick up the dlls at runtime

Right now the CMakeLists.txt file sets some fairly strict requirements on the Boost library to help make it easier to actually find all the libraries for you. Right now it's set to use a static, multi-threaded library with a shared runtime. Unless you absolutely need to use shared Boost libraries on Windows, it is highly recommended that you use the "preferred method" above to build boost.