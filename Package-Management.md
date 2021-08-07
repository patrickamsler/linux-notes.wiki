# Debian

## Advanced Package Tool APT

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

## Debian Package dpkg

Package file `.deb`
* application and/or libs
* default configuration files
* how and where to install the files that come with the package
* listing of required dependencies 

`dpkg --info htop_2.1.0-3_amd64.deb` displays information about a package file

`dpkg -l nginx` lists out installed packages that match the `nginx` 

`dpkg-deb -c htop_2.1.0-3_amd64.deb` shows all files the package is going to install

`dpkg -i htop_2.1.0-3_amd64.deb` installs the specified package

`dpkg --status htop` shows status about an installed package

`dpkg -L nginx-common` list all files of the packag installed on the system

`dpkg -r htop` removes the package but leaves the configuration files behind

`dpkg -P htop` removes the package and the configuration files

`dpkg -S nigx` searchs through the package database for a file specified `nginx`

`dpkg-reconfigure` 

# RHEL

## YUM Yellowdog Update Manger
[YUM COMMAND CHEAT SHEET](https://access.redhat.com/sites/default/files/attachments/rh_yum_cheatsheet_1214_jcs_print-1.pdf)

`/etc/yum.conf` global configuration file

`/etc/yum.repos.d/` each repository has its own configuration file inside this directory 

`/etc/yum.repos.d/redhat-rhui.repo/` repository file

`yum update` searches online repositories for updated packages and then upgrades packages

`yum search httpd` searches the repositories for packages with the string `httpd`

`yum info` lists information about a specific package

`yum list installed` displays all installed packages

`yum clean all` cleans up cache information

`yum install httpd -y` install httpd package without asking for permission

`yum remove` uninstalls a package, leaves dependencies behind

`yum autoremove` uninstall package and all its dependencies

`yum whatprovides httpd` find out what package provides a specified file name

`yum reinstall httpd` reinstalls a specified package

`yumdownloader httpd` downloads the package without installing it

## RPM

Package file `.rpm`
* Aplication or utility
* Default configuration files
* How and where to install the files that come with the package
* Listing of dependencies that the package requires

`/var/lib/rpm` rpm database

`rpm -qpi mc-4.8.19-9.el8.x86_64.rpm` displays information on a package

`rpm -qpl mc-4.8.19-9.el8.x86_64.rpm` lists files in a package

`rpm -qp mc-4.8.19-9.el8.x86_64.rpm --requires` shows required packages

`rpm -qa` lists out all installed packages

`rpm -ivh mc-4.8.19-9.el8.x86_64.rpm` install a package

`rpm -q mc` query installed package

`rpm -ql mc` list files of the installed package

`rpm -U mc` upgrades an newer version of the package

`rpm -e mc` erases an installed package

`rpm -Va` verify all installed packages

`rpm2cpio mc-4.8.19-9.el8.x86_64.rpm | cpio -idmv` extracts the files from the rpm and saves it to the current directory


