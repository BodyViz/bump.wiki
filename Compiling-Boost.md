Compiling Boost is fairly automated on all platforms. Just pick your operating system and follow the steps and you should be good to go.

## Mac OS X
The only prerequisite is that you have gcc or Xcode installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is /Users/username/Programming/Libraries/boost-1.52.0-src
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run ./bootstrap.sh

### Compiling Static Boost (*.a's) - Preferred Method
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder

### Compiling Shared Boost (*.dylibs)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder

You can use static or shared boost libs, totally up to you. I prefer static libs for boost on Mac OS X. Otherwise you have to deal with settings the DYLD_LIBRARY_PATH all the time in Xcode to properly find the dylibs which is just a pain.

## iOS
The only prerequisite is that you have Xcode installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is /Users/username/Programming/Libraries/boost-1.52.0-src
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run ./bootstrap.sh

### Setting up your user-config.jam file
1. Create a file called /Users/username/user-config.jam
1. Open the file with a text editor
1. Paste the following block in
```text
using darwin : 4.2.1~iphone
	: /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/usr/bin/g++ -arch armv7 -mthumb -fvisibility=hidden -fvisibility-inlines-hidden
	: <striper>
	: <architecture>arm <target-os>iphone
	;

using darwin : 4.2.1~iphonesim
	: /Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/usr/bin/g++ -arch i386 -fvisibility=hidden -fvisibility-inlines-hidden
	: <striper>
	: <architecture>x86 <target-os>iphone
	;
```

### Compiling Static Boost (*.a's) - **Device**
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --prefix=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared --toolset=darwin architecture=arm target-os=iphone macosx-version=iphone-6.1 -j 8 install"
 * A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0-device
 * This will build the **device version** since it uses the **arm architecture** and **iphone version**

### Compiling Static Boost (*.a's) - **Simulator**
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --prefix=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared --toolset=darwin architecture=x86 target-os=iphone macosx-version=iphonesim-6.1 -j 8 install"
 * A good example of $INSTALL_HOME is /Users/username/Programming/Libraries/boost-1.52.0-simulator
 * This will build the **simulator version** since it uses the **x86 architecture** and **iphonesim version**

### Tweaks to the Xcode project
Unfortunately, there are still a couple steps to getting boost working on the device. The first is that you need to specify which C++ Standard Library to use, otherwise you get funky linker errors.

1. Open up your Xcode project
1. Go into the Xcode "Project Settings"
1. Search for "C++"
1. Find the "C++ Standard Library" option
1. Change to "Compiler Default"
 * See this [stackoverflow thread](http://stackoverflow.com/questions/12849517/c-linking-problems-seems-like-i-cant-link-against-standard-c-stuff) for more info

The next thing you need to do is remove the armv7s architecture from the Xcode project or it won't accept the boost libraries because they're only compiled for the armv7 architecture.

1. Open up your Xcode project
1. Select your target and go into the settings
1. Search for "Valid Architectures"
1. Remove the "armv7s" architecture
 * See this [stackoverflow thread](http://stackoverflow.com/questions/12402092/file-is-universal-three-slices-but-it-does-not-contain-an-armv7-s-slice-err) for more info

Now the last thing you may want to do is use both the simulator and the device. To do this, you're going to need to set up two different project and then set the target for each of the libs you add. Follow this [stackoverflow thread](http://stackoverflow.com/questions/1736800/how-to-link-different-precompiled-libraries-for-different-build-profiles-in-xcod) to make it easier if you have no idea what I'm talking about.

## Windows
Compiling Boost is fairly automated. The only prerequisite for these instructions is that you have Visual Studio installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is C:\libraries\boost-1.52.0-src
1. Open up a terminal (run->cmd)
1. cd to $BOOST_HOME\tools\build\v2
1. Run bootstrap.bat
1. Run b2 install --prefix=$PREFIX
 * A good example of $PREFIX is C:\libraries\boost-build-1.52.0
1. Add $PREFIX\bin to your $PATH environment variable

### Compiling Static Boost (*.libs) - Preferred Method
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "b2 --stagedir=$INSTALL_HOME toolset=msvc variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is C:\libraries\boost-1.52.0
1. Create a new folder $INSTALL_HOME\include
1. Copy the $BOOST_HOME\boost folder into the $INSTALL_HOME\include folder

### Compiling Shared Boost (*.libs and *.dlls)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "b2 --stagedir=$INSTALL_HOME toolset=msvc variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is C:\libraries\boost-1.52.0
1. Create a new folder $INSTALL_HOME\include
1. Copy the $BOOST_HOME\boost folder into the $INSTALL_HOME\include folder
1. Add $INSTALL_HOME\bin to your $PATH environment variable to pick up the dlls at runtime

Right now the CMakeLists.txt file sets some fairly strict requirements on the Boost library to help make it easier to actually find all the libraries for you. Right now it's set to use a static, multi-threaded library with a shared runtime. Unless you absolutely need to use shared Boost libraries on Windows, it is highly recommended that you use the "preferred method" above to build boost.

## Linux
Compiling Boost is fairly automated. The only prerequisite is that you have gcc installed.

### Compiling Bjam
1. First download [Boost-1.52.0](http://sourceforge.net/projects/boost/files/boost/1.52.0/boost_1_52_0.tar.bz2/download)
1. Unzip the archive to $BOOST_HOME
 * A good example of $BOOST_HOME is /home/username/Programming/Libraries/boost-1.52.0-src
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run ./bootstrap.sh

### Compiling Shared Boost (*.so's) - Preferred Method
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=shared threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /home/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder
1. Add the $INSTALL_HOME to your $LD_LIBRARY_PATH to pick up the *.so's at runtime

### Compiling Static Boost (*.a's)
1. Open up a terminal
1. cd to $BOOST_HOME
1. Run "./b2 --stagedir=$INSTALL_HOME variant=release link=static threading=multi runtime-link=shared -j 8"
 * A good example of $INSTALL_HOME is /home/username/Programming/Libraries/boost-1.52.0
1. Create a new folder $INSTALL_HOME/include
1. Copy the $BOOST_HOME/boost folder into the $INSTALL_HOME/include folder

You can use static or shared boost libs, totally up to you. I prefer shared libs for boost on Linux.