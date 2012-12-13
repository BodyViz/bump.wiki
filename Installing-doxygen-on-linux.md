Installing Doxygen on Linux is not bad. You need to compile it from source if you want the latest version. Just follow these steps to get it installed properly. It is important to note that you only need to install Doxygen if you want to build the documentation for Bump. If you don't, then you can skip this step entirely. 

### Compiling and installing Doxygen
1. First download the [Doxygen source distribution](http://www.stack.nl/~dimitri/doxygen/download.html#latestsrc)
1. Unarchive it to $DOXYGEN_HOME
 * A good example of $DOXYGEN_HOME is: /home/username/Programming/Tools/doxygen-1.8.2-src
1. Open up a terminal
1. cd into $DOXYGEN_HOME
1. Type "./configure --prefix $INSTALL_HOME"
 * A good example of $INSTALL_HOME is /home/username/Programming/Tools/doxygen-1.8.2
1. make
1. make install
1. Add the $INSTALL_HOME/bin to your $PATH environment variable
