## File System
`/` root directory

`/var` dynamic content such as log files

`/home/user1` each user on the system gets an home directory

`/boot` Linux kernel, GRUB and supporting files

`/opt` optional software

`/etc` system-wide configuration files. User specifc configuration is stored in the users home directory

`/usr` user binaries and read-only data

### Binaries
`/bin` essential binaries that must be present when booting

`/usr/bin` additional binaries such as firefox (/usr may be on a different partition)

`/sbin` contains essential system administration binaries intended to run by the root user

### Libraries
`/lib` contains libraries needed by `/bin` and `/sbin`

`/usr/lib` contains libraries needed by `/usr/bin`

## Pseudo File System
Directories created in memory and mounted after boot sequence.

### /proc
Contains information about processes. One directory per process/PID.

`cat /proc/1/cmdline` shows the command that started the process

### /sys
Information about the systems hardware and kernel modules.

## Devices
`df` Reports on drive capacities and used and free space.

`lspci` Information about attached PCI devices

`lsusb` Information about USB devices

`lscpu` Information about the processor

`lsblk -f` Information about block devices

`mount` list all existing mounts

`swapon --summary` information about the swap partition and files

### /dev
Virtual file system that lists every device that is attached to the system represented as a file. Data from devices can be read with file operations. Every data written to a file will be redirected to the device. 

`echo test > /dev/stdout` redirects to stdout

`/dev/sda` first hard disk that the Kernel can recognize. SD stands for sata disk.

`/dev/sda1` `/dev/sda2` partition one and two on the first hard disk. A stands for the first disk. The numbers indicate the partition.

## Partitioning

`lsblk` list block devices

`lsblk -f` list block devices and show UUID

Device naming convention
* https://help.ubuntu.com/lts/installation-guide/amd64/apcs04.html
* https://help.ubuntu.com/lts/installation-guide/amd64/apds01.html

### Partitioning with fdisk
Creates partition with the old MBR partitioning scheme.

`fdisk -l /dev/sda` list information about the partition

`fdisk /dev/nvme0n1` partition disk

| Partition ID |                           |
|--------------|---------------------------|
| 83           | standard ext2 Linux filesystem |
| 82           | Linux swap partitions     |
| 8e           | Linux LVM Volumes         |

### Partitioning with gdisk
Similar commands as fdsik, but instead creates partition with the newer GPT partitioning scheme. 

`gdisk  /dev/nvme1n1` create GPT partition with gdisk

### Partitioning with parted

`parted /dev/nvme2n1` partition disk

use `mklabel gpt` for GPT partitions, `mklabel msdos` for legacy MBR partitions
