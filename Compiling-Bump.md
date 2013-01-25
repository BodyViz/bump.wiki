Compiling Bump is really straight forward with CMake. Just follow the step-by-step instructions for your operating system.

## Mac OS X
Compiling Bump on Mac OS X is easy using CMake (make sure you have it installed).

1. First fork it on github or download the latest release to what we'll refer to as $BUMP_HOME
 * A good example of $BUMP_HOME is /Users/username/Programming/Libraries/bump-1.0.0-src
1. Launch the CMake-Gui
1. Set the "Where is the source code:" to $BUMP_HOME
1. Set the "Where to build the binaries:" to $BUMP_HOME/build.macosx
1. Hit the Configure button
1. Select Xcode and native default compilers
1. Check both the Grouped and Advanced options
1. Under Boost
 * Set the Boost_INCLUDE_DIR
 * Set the Boost_LIBRARY_DIRS
 * Set the all the library paths as they're all required
1. Under Bump - **For Shared (*.dylibs)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_COMPILE_FRAMEWORKS - Unchecked
 * Bump_DYNAMIC_LINKING - Checked
 * Bump_INSTALL_NAME_DIR - Leave the default
1. Under Bump - **For Shared (*.framework)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_COMPILE_FRAMEWORKS - Checked
 * Bump_DYNAMIC_LINKING - Checked
 * Bump_INSTALL_NAME_DIR - Leave the default
1. Under Bump - **For Static (*.a)**
 * Bump_BUILD_DOCUMENTATION - Optional (Check only if you want to build the docs)
 * Bump_BUILD_EXAMPLES - Checked
 * Bump_BUILD_TESTS - Optional (Check only if you want to build the unittests)
 * Bump_COMPILE_FRAMEWORKS - Unchecked
 * Bump_DYNAMIC_LINKING - Unchecked
 * Bump_INSTALL_NAME_DIR - Leave the default
1. Under CMAKE
 * CMAKE_BUILD_TYPE - Debug;Release (If you are building a .framework, you can only build one at a time)
 * CMAKE_CONFIGURATION_TYPES - Debug;Release (If you are building a .framework, you can only build one at a time)
 * CMAKE_INSTALL_PREFIX - $INSTALL_HOME (/Users/username/Programming/Libraries/bump-1.0.0)
1. Under GTest
 * Set the GTEST_INCLUDE_DIR - $GTEST_HOME/include
 * Set the GTEST_LIBRARY - $GTEST_HOME/lib/libgtest.a
 * Set the GTEST_LIBRARY_DEBUG - $GTEST_HOME/lib/libgtestd.a
 * Set the GTEST_MAIN_LIBRARY - $GTEST_HOME/lib/libgtest_main.a
 * Set the GTEST_MAIN_LIBRARY_DEBUG - $GTEST_HOME/lib/libgtest_maind.a
1. Hit Generate button
1. Go the the directory $BUMP_HOME/build.macosx
1. Open up the Bump.xcodeproj with Xcode
1. If you want to build the documentation, select the "Documentation - Bump" dropdown target at the top left
 * Go ahead and build (runs Doxygen on the doxyfile that is generated for Bump)
1. Switch the build to "install" with the dropdown target at the top left
1. Build (which will compile all libs, tests and examples and install)

## Windows
Compiling Bump on Windows is easy with CMake (make sure you have it installed).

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

## Linux
Compiling Bump on Linux is easy with CMake (make sure you have it installed).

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
