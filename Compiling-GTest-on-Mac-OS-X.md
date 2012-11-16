Compiling GTest is a pain. These instructions explain how to compile it using Xcode.

### Compiling GTest
1. First download [GTest-1.6.0](http://code.google.com/p/googletest/downloads/detail?name=gtest-1.6.0.zip&can=2&q=)
1. Unzip the archive to $GTEST_HOME
** A good example of $GTEST_HOME is /Users/username/Programming/Libraries/gtest-1.6.0-src
1. Open $GTEST_HOME/xcode/gtest.xcodeproj
1. Make sure you have the 10.8 Base SDK selected
1. Make sure you have the Apple LLVM compiler 4.1 selected
1. Select the gtest-framework in the top-left dropdown to build
1. Edit the scheme to build either in release mode
1. Build the framework
1. Open a Finder window
1. cd to ~/Library/Developer/Xcode/DerivedData/gtest-*/Build/Products/Release
1. Copy the framework and static libs to $INSTALL_HOME
** A good example of $GTEST_HOME is /Users/username/Programming/Libraries/gtest-1.6.0
1. Repeat this process if you want debug libs also (not necessary)

### Compiling Static Boost (*.a)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared -j 8"
** A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0

NOTE: this is only necessary if you are working on the development of Bump. If you are just compiling Bump, GTest is completely optional as it is only used for the Bump test suite.