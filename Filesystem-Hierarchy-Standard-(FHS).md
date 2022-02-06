## File System
![](https://github.com/patrickamsler/linux-notes/blob/master/images/linux-filesystem-hierarchy.jpg?raw=true)


`/` root directory

`/var` dynamic content such as log files

`/home/user1` each user on the system gets a home directory

`/root` home directory for the root user

`/boot` Linux kernel, GRUB and supporting files

`/opt` optional software

`/etc` system-wide configuration files. User specific configuration is stored in the user's home directory

`/usr` user binaries and read-only data

`/srv` server files such as HTML

### Binaries
`/bin` essential binaries that must be present when booting

`/usr/bin` distribution-managed additional binaries such as Firefox (/usr may be on a different partition)

`/usr/local/bin` additional binaries not managed by the package manager

`/sbin` contains essential system administration binaries intended to run by the root user

### Libraries
`/lib` contains libraries needed by `/bin` and `/sbin`

`/usr/lib` contains libraries needed by `/usr/bin`

`/usr/local/lib` contains libraries needed by `/usr/local/bin`

## Pseudo File System
Directories created in memory and mounted after boot sequence.

### /proc
Contains information about processes. One directory per process/PID.

`cat /proc/1/cmdline` shows the command that started the process

### /sys
Information about the system's hardware and kernel modules.

## Devices
`df` Reports on drive capacities and used and free space.

`lspci` Information about attached PCI devices

`lsusb` Information about USB devices

`lscpu` Information about the processor

`lsblk -f` Information about block devices

`mount` list all existing mounts

### /dev
Virtual file system that lists every device that is attached to the system represented as a file. Data from devices can be read with file operations. Every data written to a file will be redirected to the device. 

`echo test > /dev/stdout` redirects to stdout

`/dev/sda` first hard disk that the Kernel can recognize. SD stands for SATA disk.

`/dev/sda1` `/dev/sda2` partition one and two on the first hard disk. A stands for the first disk. The numbers indicate the partition.

## Locate

`locate passwd` search local database for files and folders matching the string

`updatedb` update the database that the locate commands uses

## Partitioning

`lsblk` list block devices

`lsblk -f` list block devices and show UUID

`blkid /dev/nvme1n1p1` show partition IDs

Device naming convention
* https://help.ubuntu.com/lts/installation-guide/amd64/apcs04.html
* https://help.ubuntu.com/lts/installation-guide/amd64/apds01.html

### Partitioning with fdisk
Creates partition with the old MBR partitioning scheme.

`fdisk -l /dev/sda` list information about the partition

`fdisk /dev/nvme0n1` partition disk

| Partition ID |                           |
|--------------|---------------------------|
| 83           | standard ext2 Linux file system |
| 82           | Linux swap partitions     |
| 8e           | Linux LVM Volumes         |

### Partitioning with gdisk
Similar commands as fdsik, but instead creates partition with the newer GPT partitioning scheme. 

`gdisk  /dev/nvme1n1` create GPT partition with gdisk

### Partitioning with parted

`parted /dev/nvme2n1` partition disk

use `mklabel gpt` for GPT partitions, `mklabel msdos` for legacy MBR partitions

### File System

`mkfs.ext4 -L SRV /dev/nvme2n1p1` set file system type of partition

## Swap Partition
Swap can be either in a file or a partition. Creating a swap partition is recommended due to the better performance

Create Swap Partition with `fdisk` `gdisk` or `parted`, select type of partition: 82

`mkswap -L SWAPX /dev/nvme1n1p2` formats the partition to be used as swap partition, -L option sets a label with the name SWAP

`swapon -L SWAPX` enable a swap partition with the given label, is disabled again after a restart

`swapoff -L SWAPX` disables a swap partition

`free -m` show available swap and memory

To add swap partition permanently, add an entry to /etc/fstab. Reference partition either with label or UUID
```
LABLE=SWAP  swap swap defaults 0 0
```
`swapon -a` reload the /etc/fstab 

`swapon --summary` information about the swap partition and files

## Disk Usage

`df -h` disk free in human readable format

`df --total -h` disk usage total, including swap and memory

`du -h` disk usage in human readable format

`du -sh /media/shared/` disk usage of single directory

`df -i` shows available and used inodes. Inodes are used to store metadata of the file system. Every file and directory requires an inode.

`ll -i` show inodes a file and folders

`du --inodes` shows with files and folders use

## File System Maintenance 

`fsck -r LABEL=SRV` checks unmounted partitions

`e2fsck -f /dev/nvme2n1p1` check ext2, ext3 and ext4 file systems

`tune2fs -l /dev/sda2` list file system parameters

## Mount

`mount` shows all mount locations

`mount -t ext4` shows all mount locations with ext4 file system

`cat /etc/mtab` shows all mount locations, same as `mount` command

`mount /dev/nvme2n1p1 /data` mount partition to directory data

`umount /dev/nvme2n1p1 ` unmount partition

`/etc/fstab` file to set permanent mount configurations

`mount -a` mounts all partition that are configured in `/etc/fstab`