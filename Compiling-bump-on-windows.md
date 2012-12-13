Compiling Bump on Windows is really pretty straight forward with CMake. These step-by-step instructions help more if you are very new to the CMake build system.

### Compiling Bump
1. First fork it on github or download the latest release to what we'll refer to as $BUMP_HOME
 * A good example of $BUMP_HOME is C:\libraries\bump-1.0.0-src
1. Launch the CMake-Gui
1. Set the "Where is the source code:" to $BUMP_HOME
1. Set the "Where to build the binaries:" to $BUMP_HOME\build.win32
1. Hit the Configure button
1. Select "Visual Studio 2008 9" and native default compilers
1. Check both the Grouped and Advanced options
1. Under Boost
 * Set the Boost_DIR - $BOOST_HOME
 * Set the Boost_INCLUDE_DIR - $BOOST_HOME\include
 * All the other paths should be dynamically generated when you hit the "Configure" button
1. Under Bump - **For Shared (*.libs and *.dlls)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_DYNAMIC_LINKING - Checked
 * Bump_WIN32_USE_MP - Checked (Enables multi-core processing in Visual Studio)
1. Under Bump - **For Static (*.libs)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_DYNAMIC_LINKING - Unchecked
 * Bump_WIN32_USE_MP - Checked (Enables multi-core processing in Visual Studio)
1. Under CMAKE
 * CMAKE_BUILD_TYPE - Debug;Release
 * CMAKE_INSTALL_PREFIX - $INSTALL_HOME (C:\libraries\bump-1.0.0)
1. Under GTest
 * Set the GTEST_INCLUDE_DIR - $GTEST_HOME\include
 * Set the GTEST_LIBRARY - $GTEST_HOME\lib\gtest.lib
 * Set the GTEST_LIBRARY_DEBUG - $GTEST_HOME\lib\gtestd.lib
 * Set the GTEST_MAIN_LIBRARY - $GTEST_HOME\lib\gtest_main.lib
 * Set the GTEST_MAIN_LIBRARY_DEBUG - $GTEST_HOME\lib\gtest_maind.lib
1. Hit Generate button
1. Go the the directory $BUMP_HOME\build.win32
1. Open up the ALL_BUILD.vcproj with Visual Studio
1. If you want to build the documentation, right-click on the "Documentation - Bump" project and select Build
 * Runs Doxygen on the doxyfile that is generated for Bump
1. Right-click on the "install" target and select Build (compiles all libs, tests and examples and installs)
