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
