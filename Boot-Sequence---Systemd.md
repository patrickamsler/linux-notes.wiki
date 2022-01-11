## Boot Sequence
1. BIOS POST
2. Master boot record, legacy Grub or Grub2
3. Load Linux kernel
4. init or systemd

### Legacy Grub
Located in the master boot record, the first 512 bytes of the physical disk. `/boot/grub`. Configuration in grub.conf

1. Stage 1: `boot.img`
2. Stage 1.5: `core.img`
3. Stage 2: `grub.conf`/`menu.lst` configuration file and `device.map` that indicates where the kernel is located

### init
`/sbin/init` First process that initializes the system. Init calls bash scripts in serial, on after another.

### systemd
Replacement for init process that is used be the most Linux distributions nowadays. Starts processes in parallel. It can also listen to events e.g. if new hardware gets attached. Systemd has instructions for each daemon that it starts in a text file, so called unit files.

![](https://github.com/patrickamsler/linux-notes/blob/master/images/linux-boot-process-systemd.jpg?raw=true)

`/usr/lib/systemd/system` Unit file location provided by package installation

`/etc/systemd/system` Unit file location for admins

`systemctl start nginx.service` start a service

`systemctl stop nginx.service` stop a service

`systemctl status nginx.service` show status for a service

`systemctl restart nginx.service` restart a service

`systemctl reload nginx.service` reload the service without interrupting normal functionality

`systemctl disable nginx.service` Disable the service to not start automatically at boot time

`systemctl enable nginx.service` Enable the service to start automatically at boot time

`systemctl list-unit --all` Display units. --all flag displays also the inactive units

`systemctl list-unit-files` Display all unit files.

`systemctl list-unit-files -t target` Display all unit files of a certain type. E.g target, service, mount, device ...

`systemctl cat nginx.service` Display content of a unit file

`journalctl -b` Display system log messages from the kernel and applications. The -b flag limits the output to the current boot.

`journalctl -k -b` Display only the kernel logs. Same as `dmesg`

`journalctl -u nginx.service` Display logs for a unit


### Runlevels
Classic init system:

0. halt
1. single user mode
2. multi-user mode without networking
3. multi-user mode with networking
4. reserved for custom environment
5. multi-user with network and graphic desktop
6. reboot

`runlevel` shows the actual run level you are in

`init 3` change to run level 3

Systemd replaced run levels with targets:

* multi-user.target - similar to runlevel 3
* graphical.target - multi-user with desktop
* rescue.target - rescue shell with basic systems and mounted file system
* basic.target - used during the boot process, first target before other target takes over
* sysint.target - system initialization
* man 5 systemd.target - defines the target unit configuration
* man 7 systemd.special - listing of all target units and definitions

`systemctl list-unit -t target` displays all targets

`systemctl get-default` shows the actual target of systemd

`systemctl set-default graphical.target` change default target


## Shutdown and Reboot
`init 6` reboot the system, same as `reboot` or `shutdown -r now`

`shutdown -h 1 minute` shutdown the system in one minute

`systemctl reboot.target` reboot the system

`systemctl shutdown.target` shutdown the system

`wall` send messages to other users, enter text and send with ctrl+d