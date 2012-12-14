Compiling Bump on Linux is really pretty straight forward with CMake. These step-by-step instructions help more if you are very new to the CMake build system.

### Compiling Bump
1. First fork it on github or download the latest release to what we'll refer to as $BUMP_HOME
 * A good example of $BUMP_HOME is /home/username/Programming/Libraries/bump-1.0.0-src
1. Launch the CMake-Gui
1. Set the "Where is the source code:" to $BUMP_HOME
1. Set the "Where to build the binaries:" to $BUMP_HOME/build.linux64
1. Hit the Configure button
1. Select "Unix Makefiles" and native default compilers
1. Check both the Grouped and Advanced options
1. Under Boost
 * Set the Boost_INCLUDE_DIR
 * Set the Boost_LIBRARY_DIRS
 * Set the all the library paths as they're all required
1. Under Bump - **For Shared (*.so's)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_DYNAMIC_LINKING - Checked
1. Under Bump - **For Static (*.a)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_DYNAMIC_LINKING - Unchecked
1. Under CMAKE
 * CMAKE_BUILD_TYPE - Release
 * CMAKE_INSTALL_PREFIX - $INSTALL_HOME (/Users/username/Programming/Libraries/bump-1.0.0-release)
1. Under GTest
 * Set the GTEST_INCLUDE_DIR - $GTEST_HOME/include
 * Set the GTEST_LIBRARY - $GTEST_HOME/lib/libgtest.a
 * Set the GTEST_LIBRARY_DEBUG - $GTEST_HOME/lib/libgtestd.a
 * Set the GTEST_MAIN_LIBRARY - $GTEST_HOME/lib/libgtest_main.a
 * Set the GTEST_MAIN_LIBRARY_DEBUG - $GTEST_HOME/lib/libgtest_maind.a
1. Hit Generate button
1. Go the the directory $BUMP_HOME/build.linux64
1. If you want to build the documentation, type "make Documentation_bump"
 * Runs Doxygen on the doxyfile that is generated for Bump
1. make -j 8 install (compiles the libs, unittests and examples and installs them all)
1. Run the same steps for Debug by creating a build.linux64-debug directory
