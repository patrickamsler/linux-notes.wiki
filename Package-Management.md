## Debian

### Advanced Package Tool APT

`/etc/apt/sources.list` repository locations for packages

`apt-get update` updates the local cache with a listing of packages that can be updated or upgraded

`apt-get install chromium-browser` install the application with all dependent packages

`apt-get remove chromium-browser` removes the installed packge, the dependencies and configuration files are not removed

`apt autoremove` removes unused dependencies

`apt-get purge chromium-browser` removes the package from the system and associated configuration files

`apt-get upgrade` upgrades only existing packages that have upgrade available

`apt-get dist-upgrade` upgrads all packages on the system and also installs new packages of the distribution

`apt-get download` downloads a package, but does not install 

`apt-cache search nginx` searches in the local cache for a package with the pattern `nginx`

`apt-cache show nginx` shows information about a package

`apt-cache showpkg nginx` shows more detaild information about a package

`apt list --installed` shows all installed packages

### Debian Package dpkg

Package file `.deb`
* application and/or libs
* default configuration files
* how and where to install the files that come with the package
* listing of required dependencies 

`dpkg --info htop_2.1.0-3_amd64.deb` displays information about a package file

`dpkg -l nginx` lists out installed packages that match the `nginx` 

`dpkg-deb -c htop_2.1.0-3_amd64.deb` shows all files the package is going to install

`dpkg -i htop_2.1.0-3_amd64.deb` installs the specified package

`dpkg --status htop` same as info but less information

`dpkg --status htop` same as info but less information

`dpkg -L nginx-common` list all files of the packag installed on the system

`dpkg -r htop` removes the package but leaves the configuration files behind

`dpkg -P htop` removes the package and the configuration files

`dpkg -S nigx` searchs through the package database for a file specified `nginx`

`dpkg-reconfigure` 

## YUM and RPM

