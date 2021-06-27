## File System
`/` root directory

`/var` dynamic content such as log files

`/home/user1` each user on the system gets an home directory

`/boot` Linux kernel and supporting files

`/opt` optional software

## Pseudo File System
Directories created in memory and mounted after boot sequence.

### /proc
Contains information about processes. One directory per process/PID.

`cat /proc/1/cmdline` shows the command that started the process

### /sys
Information about the systems hardware and kernel modules.


## Kernel Utilities
`uname` Displays information about the kernel

`lsmod` Displays all loaded kernel modules

`modinfo ${moduleName}` Displays info about a kernel module

`modprobe` Load and unload modules dynamically


## Devices
`lspci` Information about attached PCI devices

`lsusb` Information about USB devices

`lscpu` Information about the processor

`lsblk` Information about block devices

`mount` list all existing mounts

`swapon --summary` information about the swap partition and files

### /dev
Virtual file system that lists every device that is attached to the system represented as a file. Data from devices can be read with file operations. Every data written to a file will be redirected to the device. 

`echo test > /dev/stdout` redirects to stdout

`/dev/sda` first hard disk that the Kernel can recognize. SD stands for sata disk.

`/dev/sda1` `/dev/sda2` partition one and two on the first hard disk. A stands for the first disk. The numbers indicate the partition.

`fdisk -l /dev/sda` list information about the partition

### LVM
![](https://github.com/patrickamsler/linux-notes/blob/master/images/lvm-layout.png?raw=true)

`pvs` list physical volumes

`vgs` list volume groups

`lvs` list the logical volumes