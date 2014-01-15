This tutorial explains how to setup OpenGL-rendering and Tinia on an Amazon EC2 GPU instance.
Please consult [Amazon Web Services](http://aws.amazon.com/) on how to run GPU instances, as that is not covered here.

## OpenGL setup
This guide uses an Ubuntu Server 12.04 HVM AMI, but it has also been successfully tested with a Red Hat Entrepise Linux 6.4 HVM AMI, though the technical steps will be slightly different.

You need to start a new GPU instance using a Ubuntu Server 12.04.* HVM AMI. 

### Install NVIDIA drivers

Currently we have to use the drivers from the CUDA package to get headless rendering to work on Amazon. 
 Install CUDA from www.nvidia.com/cuda . Download the [64-bit debian package for Ubuntu 12.04](http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1204/x86_64/cuda-repo-ubuntu1204_5.5-0_amd64.deb), then issue the following commands:
   
    sudo dpkg -i <path to downloaded deb-package>
    sudo apt-get update
    sudo apt-get install cuda-5-5

Install ```linux-image-extra``` and ```x11-xserver-utils``` (they will be needed by the nvidia module and we need the X tools later on)

    sudo apt-get install linux-image-extra-$(uname -r) x11-xserver-utils mesa-utils

Once installed, we need to load the nvidia module, so execute 

    sudo modprobe nvidia

Enable headless mode by executing ```sudo sudo nvidia-xconfig --enable-all-gpus```. The default configuration will create XF86Config, but we need xorg.conf so do a 

    sudo cp /etc/X11/XF86Config /etc/X11/xorg.conf

Now it is time to start X, you probably normally want to run this in a [screen session](http://www.howtoforge.com/linux_screen), but for testing purposes it is enough to run 

    sudo X:0

Once X is up and running it is time to test some OpenGL-rendering. Either detach from your screen session or log into the server in another SSH session. We want to test out the glxgears program (though most other OpenGL program should work by now), to start the glxgears program do

    export DISPLAY=:0
    glxgears

If everything worked you should get some output after a couple seconds telling you the achieved FPS (it will typically be around 17 000 FPS).

## Installing Tinia
You just need one small alteration from the [ordinary installation instructions for Tinia](https://github.com/sintefmath/tinia/wiki/Compilation-instructions): You need to pass the ```-DTinia_AMAZON=ON``` option to cmake, i.e. when you run the cmake configuration you need to execute:

    cmake <other options here> -DTinia_AMAZON=ON
