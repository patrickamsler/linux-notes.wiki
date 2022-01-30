# Links

![](https://github.com/patrickamsler/linux-notes/blob/master/images/f7Ijz.jpeg?raw=true)

## Soft Links
A special file that points to an existing file. If the original file is removed, the soft link is broken.

`ln -s Documents/test.txt test.txt.lnk` create symbolic link to a file

`unlink test.txt.lnk` removes a link from a file

## Hard Links
Pointer to a file. If you change the name of the file, the link still points to the file.

Limitations
* Only for regular files not directories
* Cannot span multiple file systems

`ln Documents/test.txt test.txt.lnk` create hard link to a file