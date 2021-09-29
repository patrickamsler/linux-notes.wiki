# Archive and Compression

## TAR
`tar -cf content-bak.tar content-dir` create a tarball

`tar -tf content-back.tar` list the content of the archive

`tar -xf content-back.tar` unpack archive

`tar -czf content-bak.tar.gz content-dir` create gzip compressed tarball

`tar -xzf content-bak.tar.gz content-dir` unpack gzip compressed tarball

`tar -cjf content-bak.tar.bz2 content-dir` create a bzip2 compressed tarball

`tar -xjf content-bak.tar.bz2 content-dir` unpack a bzip2 compressed tarball

## GZIP and BZIP2
`gzip passwd` compress file with gzip

`gunzip passwd.gz` uncompress file

`bzip2 passwd` compress file with gzip

`bunzip2 passwd.gz` uncompress file

