This guide will cover the basics of how you can get a copy of the POLARIS source and start developing your own agent-based program.


1. If you have never used git, we recommend using TortoiseGit: https://code.google.com/p/tortoisegit/
1. Clone the polaris repository from here: https://github.com/anl-tracc/polaris.git
1. Download the library dependencies from here: http://sourceforge.net/projects/polaris-t/files/opt.7z/download
1. Put the dependencies in your main drive i.e.: C:\opt\polarisdeps\...
1. Get a copy of CMake: http://www.cmake.org/cmake/resources/software.html
1. Run these commands:
 1. mkdir build
 2. cd build
 3. cmake -G "Visual Studio 10 Win64" -DCMAKE_CONFIGURATION_TYPES=Release;Debug ..
1. Open Visual Studio and get started!

Please note that currently POLARIS can only be compiled with a non-express version of Visual Studio 2010. We are in the process of ensuring compatibility for Visual Studio 2013 and GCC.

####Next
[Building Your First Agent](https://github.com/anl-tracc/polaris/wiki/Building Your First Agent)
