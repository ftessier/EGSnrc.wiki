## Overview

One way to install EGSnrc in its native GNU/Linux environment is to create a Linux virtual machine (the guest OS) on your actual machine (the host OS). The following instructions will guide you through the required steps using the free VirtualBox software (https://www.virtualbox.org/).

**Attention:** in a VirtualBox guest the number of virtual cpus is limited to the number of _physical_ cores in the host computer. For example, the [Intel Core i9-9900K processor](https://www.intel.com/content/www/us/en/products/processors/core/i9-processors/i9-9900k.html) has 16 threads (which is reported as 16 cpus by the system), but only 8 physical cores (2 threads per core). This means that on a computer equipped with that particular processor, only 8 cpus can be used buy the guest).

Installing EGSnrc in a VirtualBox guest Linux system involves 3 steps:

1. Install VirtualBox on the host computer
2. Create a Linux Virtual Machine
3. Install a Linux distribution on the virtual machine
4. Download EGSnrc
5. Configure EGSnrc

## 1. Install VirtualBox on the computer

Download the latest VirtualBox installer for your computer from https://www.virtualbox.org/ and follow the corresponding installation instructions. You should at this point be able to launch the VirtualBox program.

## 2. Create a Linux Virtual Machine

**Note:** we opt here for the "Lubuntu" Linux (https://lubuntu.net/) virtual machine, but feel free to pick your favorite Linux flavor instead. If you are new to Linux, stick to Lubuntu, so that you can follow these instructions exactly.

1. Download the `.iso` image file for the latest Lubuntu 64-bit linux distribution: [https://lubuntu.net/downloads/](https://lubuntu.net/downloads/). The file is about 2 GB in size, so it might take a little while...

2. In VirtualBox, click on `New` to create a New virtual machine instance. Select a name for this machine, the `Linux` type, and the `Ubuntu (64-bit)` version. 
    
    <img src="https://github.com/nrc-cnrc/EGSnrc/wiki/images/egs-virtualbox-01.png" width="400">