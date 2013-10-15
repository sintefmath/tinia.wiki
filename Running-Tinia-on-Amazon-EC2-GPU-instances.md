1. Apply for permission to start images on Amazon GPU instances (cg1.4xlarge), using the request form at http://aws.amazon.com/contact-us/ec2-request/
1. Start an Ubuntu Server 13.04 HVM
1. Install linux-image-extra `sudo apt-get install linux-image-extra-$(uname -r) x11-xserver-utils`
1. Install CUDA from www.nvidia.com/cuda
1. Execute ´sudo modprobe nvidia´
1. Enable headless mode by executing ´sudo sudo nvidia-xconfig --enable-all-gpus´
1. ´sudo cp /etc/X11/XF86Config /etc/X11/xorg.conf´
1. Start X ´sudo X:0´
1. ´export DISPLAY=:0´
1. Execute ´xhost + local´ (yes this is a security hole).
1. Test that you can start glxgears
1. Download and install Tinia, HEAD is currently not working, use commit 933b7ac77e721716aec9d5d4986ba285cfb65dd6

