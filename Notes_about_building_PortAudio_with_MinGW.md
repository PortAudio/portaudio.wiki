This page contains notes about building PortAudio with MinGW.

MinGW is a port of the gcc compiler toolchain to MS Windows. A related project is MSYS, which provides the Unix basic command line tools such as bash, ls, cp, etc. These are needed for running shell scripts. Note that the mingw project has now forked into two different projects (mingw and mingw-w64), the relevant differences are discussed below.

h2. PortAudio vs. MingGW: status and compatibility

Compiling PortAudio with MinGW is (mostly) supported (depending on the host API). If you have trouble building PortAudio after reading this page, please let us know on the PortAudio mailing list and we'll try to help.

h2. Installing and Running MinGW

Before you can use the MinGW compiler you need to install it. You'll also need to install MSYS, which provides the command line environment for running ./configure and make.

MinGW recommends using their automated gui installer _mingw-get-setup.exe_. Check out the [[url:http://www.mingw.org/wiki/Getting_Started|MinGW Getting Started page]] for details.

Once it's installed you need to run a MinGW command shell. You can do this by manually running bash from a Windows command prompt, or by setting up a shortcut or batch file to do the same. If you install the GUI version of MSYS you may even get a separate command shell GUI that you can run. Whatever you do you need to make sure that you have the MSYS and MinGW tools in your path. One way to do this temporarily, at a Windows command prompt is the following:

First open a Windows command prompt, then (temporarily) add MinGW and MSYS binary directories to your path. (Important: MinGW recommends that you do not edit your global path). Note that I add the directories to the start of the search path here to avoid conflict with other commands in my path:

bc. C:\Users\Ross> set PATH=c:\MinGW\bin;c:\MinGW\msys\1.0\bin;%PATH%

Now you should be able to run bash (the MSYS shell):

bc. C:\Users\Ross> bash
bash-3.1$

And gcc should be available:

bc. bash-3.1$ gcc --version
gcc.exe (GCC) 4.8.1
Copyright (C) 2013 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

From that point you should be in a position to build PortAudio.



