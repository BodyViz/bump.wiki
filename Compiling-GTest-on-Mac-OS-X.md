Compiling GTest is a pain. These instructions explain how to compile it using Xcode. This is only necessary if you are working on the development of Bump. If you are just compiling Bump, GTest is completely optional as it is only used for the Bump test suite.

### Compiling GTest as Static (*.a's)
1. First download [GTest-1.6.0](http://code.google.com/p/googletest/downloads/detail?name=gtest-1.6.0.zip&can=2&q=)
1. Unzip the archive to $GTEST_HOME
 * A good example of $GTEST_HOME is /Users/username/Programming/Libraries/gtest-1.6.0-src
1. Open $GTEST_HOME/xcode/gtest.xcodeproj
1. Select the gtest project
 * Under Build Settings, make sure you have the 10.8 Base SDK selected
 * Under Build Settings, make sure you have the Apple LLVM compiler 4.1 selected
1. Select the gtest-framework target
 * Under Build Settings, make sure you have the "Symbols Hidden by Default" set to "No" (removes visibility errors when compiling the Bump unittests)
1. Select the gtest-static target
 * Under Build Settings, make sure you have the "Symbols Hidden by Default" set to "No"
1. Select the gtest_main-static target
 * Under Build Settings, make sure you have the "Symbols Hidden by Default" set to "No"
1. Select the Check target in the top-left dropdown to build
1. Edit the scheme to build in Release
1. Build the target (the samples and tests fail, but the framework and libraries succeed)
1. Open a Finder window
1. cd to ~/Library/Developer/Xcode/DerivedData/gtest-*/Build/Products/Release
1. Copy the static libs to $INSTALL_HOME/lib
 * A good example of $GTEST_HOME is /Users/username/Programming/Libraries/gtest-1.6.0
1. Edit the scheme to build in Debug
1. Build the target (the samples and tests fail, but the framework and libraries succeed)
1. Open a Finder window
1. cd to ~/Library/Developer/Xcode/DerivedData/gtest-*/Build/Products/Debug
1. Rename the gtest-static.a to gtest-staticd.a and the gtest_main-static.a to gtest_main-staticd.a
1. Copy the Debug static libs to $INSTALL_HOME/lib
1. Copy the $GTEST_HOME/include directory to $INSTALL_HOME/include

As you can see, this methods uses the static gtest libs and not the framework. If you want to use the framework, then you'll have to figure it out on your own :-(
