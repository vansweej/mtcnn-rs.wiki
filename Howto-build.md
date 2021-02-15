# How to build on Linux
## Introduction
The description below is kept as distro neutral as possible.
As for choice of video card, it must be capable to run tensorrt version 7.
## packages to install
Install the following packages according to your distro instructions:
* standard development environment (build-essential in Ubuntu)
* clang
* cmake
* latest nvidia driver
* CUDA 10.2 SDK
* version 8.x of cudnn (latest version)
* Tensorrt version 7.1.3.4
## Environment
Setup the environment to do cuda/cudnn developing. The build requires one extra environment variable, which is TRT_INSTALL_DIR. 
Makes this point to the directory where tensorrt has been unzipped.
Getting some Nvidia demos working helps with the setup