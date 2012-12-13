Compiling GTest on linux isn't bad. You want to use CMake to make it the easiest. It is important to note that compiling GTest is only necessary if you are working on the development of Bump. If you are just compiling Bump, GTest is completely optional as it is only used for the Bump test suite.

### Compiling GTest as Static (*.a's) - Preferred Method
1. First download [GTest-1.6.0](http://code.google.com/p/googletest/downloads/detail?name=gtest-1.6.0.zip&can=2&q=)
1. Unzip the archive to $GTEST_HOME
 * A good example of $GTEST_HOME is /home/username/Programming/Libraries/gtest-1.6.0-src
1. Launch CMake (cmake-gui)
1. Set the "Where is the source code:" to $GTEST_HOME
1. Set the "Where to build the binaries:" to $GTEST_HOME/build.linux64
1. Hit the Configure button
1. Select "Unix Makefiles" and native default compilers
1. Check both the Grouped and Advanced options
1. Under Ungrouped Entries:
 * BUILD_SHARED_LIBS - Unchecked
1. Under CMake:
 * CMAKE_CONFIGURATION_TYPES - Debug
1. Under gtest:
 * gtest_build_samples - Unchecked
 * gtest_build_tests - Unchecked
 * gtest_disable_pthreads - Unchecked
 * gtest_force_shared_crt - Checked
1. Hit the Configure button again (keep hitting under all red goes away)
1. Hit the Generate button
1. Go to the directory $GTEST_HOME/build.linux64
1. Type "make -j 8"
1. Rename libgtest.a to libgtestd.a
1. Rename libgtest_main.a to libgtest_maind.a
1. Type "cp -R build.linux64-release build.linux64-debug"
1. Create the $INSTALL_HOME/lib directory
 * A good example of $INSTALL_HOME is /home/username/Programming/Libraries/gtest-1.6.0
1. Copy libgtestd.a and libgtest_maind.a to $INSTALL_HOME/lib
1. Launch CMake (cmake-gui)
1. Under CMake:
 * CMAKE_CONFIGURATION_TYPES - Release
1. Hit the Configure button again (keep hitting under all red goes away)
1. Hit the Generate button
1. Go to the directory $GTEST_HOME/build.linux64
1. Type "make -j 8"
1. Copy libgtest.a and libgtest_main.a to $INSTALL_HOME/lib
1. Copy the $GTEST_HOME/include folder to $INSTALL_HOME/include

It doesn't matter whether you use static or shared GTest libraries for working on Bump. Totally your preference. If you want to use shared libraries, then slightly alter the CMake settings and make sure to set your LD_LIBRARY_PATH environment variable. I personally prefer to use static libraries to avoid having to set more environment variables.