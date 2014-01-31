This page contains notes about building PortAudio with MinGW.

MinGW is a port of the gcc compiler toolchain to MS Windows. A related project is MSYS, which provides the Unix basic command line tools such as bash, ls, cp, etc. These are needed for running shell scripts. Note that the mingw project has now forked into two different projects (mingw and mingw-w64), the relevant differences are discussed below.

h2. PortAudio vs. MingGW: status and compatibility

Compiling PortAudio with MinGW is (mostly) supported (depending on the host API). If you have trouble building PortAudio after reading this page, please let us know on the mailing list and we'll try to help.

h2. MinGW basics

Before you can use the MinGW compiler you need to install it. You'll also need to install MSYS, which provides the command line environment for running ./configure and make.

MinGW recommends using their automated gui installer _mingw-get-setup.exe_. Check out the [[url:http://www.mingw.org/wiki/Getting_Started|MinGW Getting Started page]] for details.  