![](https://github.com/patrickamsler/linux-notes/blob/master/images/ls-l.png?raw=true)


![](https://github.com/patrickamsler/linux-notes/blob/master/images/mode.png?raw=true)

**Octal Permissions**
* 4 = read permission
* 2 = write permission
* 1 = execute permission
* 0 = no permission

**File Types**
* – = regular file
* d = directory
* c = character device file
* b = block device file
* s = local socket file
* p = named pipe
* l = symbolic link

## Change Mode

`chmod o-r secret.txt` remove read permission from others

`chmod g+w secret.txt` add write permission to group

`chmod -R o-r Documents/*` recursively remove read permission from others in given folder

`chmod u+x secret.txt` add execute permission for user

`chmod +x secret.txt` add execute permission for user, group and others

`chmod 600 secret.txt` set permissions for user, group and others with octal values

### SUID - user id bit
Files with an 's' in the place of the 'x' have set the user id bit. If the executable with the 's' bit is launched, it runs with the privileges of the file owner and not with the privileges of the user that started it. Example is `/usr/bin/passwd`, each user on the system can change the password, but to write to `/etc/passwd` root permission is needed.

`chmod 4764 test.sh` leading 4 sets the user id bit. 

`chmod u+s test.sh` set the user id bit 

```sh
-rwsrw-r--  1 patrick patrick    0 Jan 16 09:52 test.sh
```

`chmod 0764 test.sh` leading 0 unsets the user id bit

```sh
-rwxrw-r--  1 patrick patrick    0 Jan 16 09:52 test.sh
```

### GUID - group id bit
Files and folders with the 's' in the place of the 'x' permission within the groups's column. Useful for shared group directories. 

`chmod -R 2770 /srv/team` set recursively the group bit with a leading 2

`chmod -R g+s /srv/team` set recursively the group bit

If user harry or sally creates a new file, the file inherits the group owner ship of the directory
```sh
-rwxrwS---  1 harry team    0 Jan 16 09:52 file1.txt
-rwxrwS---  1 sally team    0 Jan 16 09:52 file1.txt
```

### Sticky Bit
This permission has a 't' in place of an 'x' in the other's column. This permission only allows the creator of a file to remove the file. Example is the `/tmp` directory.

`chmod 1777 /srv/sticky` create sticky bit with leading 1

## Change Ownership

The only user that can change ownership of files is the root account

`chown username:groupname test.txt` change user and group of file

`chown username test.txt` change user of file

`chown :groupname test.txt` change group of file

`chgrp username test.txt` change group of file

## Default Permissions

* 777 = default permission for directories
* 666 = default permission for files

`umask` show umask

For umask 0022:
* Directories: 777 - 0022 = 755
* Files: 666 - 0022 = 644

```
drwxr-xr-x  2 patrick patrick 4096 Jan 16 10:47 .
-rw-r--r--  1 patrick patrick    0 Jan 16 10:47 test.txt
```

`umask u=rwx,g=,o=` change umask for current shell to 0077


