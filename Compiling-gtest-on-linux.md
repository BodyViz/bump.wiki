Compiling GTest on linux isn't bad. You want to use CMake to make it the easiest. It is important to note that compiling GTest is only necessary if you are working on the development of Bump. If you are just compiling Bump, GTest is completely optional as it is only used for the Bump test suite.

### Compiling GTest as Static (*.a's) - Preferred Method
1. First download [GTest-1.6.0](http://code.google.com/p/googletest/downloads/detail?name=gtest-1.6.0.zip&can=2&q=)
1. Unzip the archive to $GTEST_HOME
 * A good example of $GTEST_HOME is /home/username/Programming/Libraries/gtest-1.6.0-src
1. Launch CMake (cmake-gui)
1. Set the "Where is the source code:" to $GTEST_HOME
1. Set the "Where to build the binaries:" to $GTEST_HOME/build.linux64-release
1. Hit the Configure button
1. Select "Unix Makefiles" and native default compilers
1. Check both the Grouped and Advanced options
1. Under Ungrouped Entries:
 * BUILD_SHARED_LIBS - Unchecked
1. Under CMake:
 * CMAKE_CONFIGURATION_TYPES - Release
1. Under gtest:
 * gtest_build_samples - Unchecked
 * gtest_build_tests - Unchecked
 * gtest_disable_pthreads - Unchecked
 * gtest_force_shared_crt - Checked
1. Hit the Configure button again (keep hitting under all red goes away)
1. Hit the Generate button
1. Go to the directory $GTEST_HOME
1. Type "cp -R build.linux64-release build.linux64-debug"
1. Launch CMake (cmake-gui)
1. Set the "Where is the source code:" to $GTEST_HOME
1. Set the "Where to build the binaries:" to $GTEST_HOME/build.linux64-debug
1. Under CMake:
 * CMAKE_CONFIGURATION_TYPES - Debug
1. Hit the Configure button again (keep hitting under all red goes away)
1. Hit the Generate button
1. Go to the directory $GTEST_HOME/build.linux64-debug
1. Type "make -j 8"
1. Go to the $GTEST_HOME/$GTEST_HOME/build.linux64-debug/Debug folder
 * Delete everything except the *.a files
 * Add a "d" to the end of all the files
 * Create the $INSTALL_HOME\lib directory
 * Copy all the $GTEST_HOME/build.linux64/Debug/*.a files to $INSTALL_HOME/lib
1. Go to the directory $GTEST_HOME/build.linux64-release
1. Type "make -j 8"
1. Go to the $GTEST_HOME/$GTEST_HOME/build.linux64-release/Release folder
 * Delete everything except the *.a files
 * Copy all the $GTEST_HOME/build.linux64/Release/*.a files to $INSTALL_HOME/lib
1. Copy the $GTEST_HOME\include folder to $INSTALL_HOME\include

### Compiling GTest as Shared (*.libs and *.dlls)
1. First download [GTest-1.6.0](http://code.google.com/p/googletest/downloads/detail?name=gtest-1.6.0.zip&can=2&q=)
1. Unzip the archive to $GTEST_HOME
 * A good example of $GTEST_HOME is C:\libraries\gtest-1.6.0-src
1. Launch CMake (cmake-gui)
1. Set the "Where is the source code:" to $GTEST_HOME
1. Set the "Where to build the binaries:" to $GTEST_HOME\build.win32
1. Hit the Configure button
1. Select "Visual Studio 2008 9" and native default compilers
1. Check both the Grouped and Advanced options
1. Under Ungrouped Entries:
 * BUILD_SHARED_LIBS - Checked
1. Under CMake:
 * CMAKE_CONFIGURATION_TYPES - Debug;Release
 * CMAKE_INSTALL_PREFIX - $INSTALL_HOME (C:\libraries\gtest-1.6.0)
1. Under gtest:
 * Uncheck everything
1. Hit the Configure button again (keep hitting under all red goes away)
1. Hit the Generate button
1. Go the the directory $GTEST_HOME\build.win32
1. Open the ALL_BUILD.vcproj with Visual Studio
1. Set the build type to Debug
1. Right click on the ALL_BUILD project and select Build
1. Set the build type to Release
1. Right click on the ALL_BUILD project and select Build
1. Go to the $GTEST_HOME\build.win32\Debug folder
 * Delete everything except the *.dll, *.lib and *.pdb files
 * Add a "d" to the end of all the files
 * Create the $INSTALL_HOME\lib and $INSTALL_HOME\bin directories
 * Copy all the $GTEST_HOME\build.win32\Debug\*.dll files to $INSTALL_HOME\bin
 * Copy all the $GTEST_HOME\build.win32\Debug\*.lib and *.pdb files to $INSTALL_HOME\lib
1. Go to the $GTEST_HOME\build.win32\Release folder
 * Delete everything except the *.dll and *.lib files
 * Copy all the $GTEST_HOME\build.win32\Debug\*.dll files to $INSTALL_HOME\bin
 * Copy all the $GTEST_HOME\build.win32\Debug\*.lib files to $INSTALL_HOME\lib
1. Copy the $GTEST_HOME\include folder to $INSTALL_HOME\include
1. Add the $INSTALL_HOME\bin to the $PATH environment variable to pick up the dlls at runtime

It doesn't matter whether you use static or shared GTest libraries for working on Bump. Totally your preference. I personally prefer to use static libraries to avoid having to set the $PATH environment variable. Plus it's just easier....less files to deal with.