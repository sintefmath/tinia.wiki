This document describes how to set up Tinia on a standard RHEL 6 installation. The walkthrough requires access to the [yum install command](https://access.redhat.com/site/solutions/9934). 

## Install packages from Yum

First we need to install some packages provided by yum, namely the group package "Development Tools" and the packages 
* qt-devel
* git
* cmake
* libXmu-devel
* libXi-devel
* freeglut-devel
* boost-devel
* libxml2-devel
* apr-devel
* httpd-devel

To install these packages, issue the following two commands:

```yum groupinstall "Development Tools"```
```yum install qt-devel git cmake libXmu-devel libXi-devel freeglut-devel boost-devel libxml2-devel apr-devel httpd-devel```

## Installing and compiling GLEW

You need to manually install and compile [GLEW (The OpenGL Extension Wrangler Library)](http://glew.sourceforge.net/). You can download the newest [version (1.10.0) of GLEW here](http://sourceforge.net/projects/glew/files/glew/1.10.0/glew-1.10.0.tgz/download). 
The following commands compiles and install GLEW to a folder of your choosing (e.g. /home/<username>/local):

```tar xvf <path to downloaded glew-1.10.0.tgz>```

```GLEW_DEST=<install path for GLEW> make install```

## Installing GLM

You need to manually install [GLM (OpenGL Mathematics)](http://glm.g-truc.net/0.9.4/index.html). You can [download GLM directly here](http://sourceforge.net/projects/ogl-math/files/glm-0.9.4.6/glm-0.9.4.6.zip/download). GLM is a headers only library, so no compiling is needed. To install simply issue 

```unzip <path to downloaded glm-0.9.4.6.zip>```
```cp -r glm/glm <install path for GLEW>/include/```

## Downloading and compiling Tinia

You can get Tinia directly from http://github.com/sintefmath/tinia or you can clone the repository yourself using git:
```git clone http://github.com/sintefmath/tinia.git```

To compile Tinia, you should first make a separate build catalog, then issue cmake from that catalog, like this (```<install path for tinia>``` and ```<install path for GLEW>``` **can** be the same):

```cd tinia```

```mkdir build```

```cmake .. -DCMAKE_PREFIX_PATH=<install path for GLEW> -DCMAKE_INSTALL_PREFIX=<install path for tinia>```

```make -j9 install```

To test if the installation was successful, you can run the command

```<install path for tinia>/bin/simple_qt_job```

(Note that you need to have ```<install path for tinia>/lib``` in ```LD_LIBRARY_PATH``` so you might need to start it with

```LD_LIBRARY_PATH="<install path for tinia>/lib" <install path for tinia>/bin/simple_qt_job```