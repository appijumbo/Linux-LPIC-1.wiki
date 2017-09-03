# 102.1 Design hard disk layout
Description: Candidates should be able to design a disk partitioning scheme for a Linux system.

Key Knowledge Areas:
Allocate filesystems and swap space to separate partitions or disks
Tailor the design to the intended use of the system
Ensure the /boot partition conforms to the hardware architecture requirements for booting
Knowledge of basic features of LVM

Terms and Utilities:

    / (root) filesystem
    /var filesystem
    /home filesystem
    /boot filesystem
    swap space
    mount points
    partitions

[IBM: Hard disk layout](https://www.ibm.com/developerworks/library/l-lpic1-102-1/)

[Opensource: An introduction to Linux filesystems](https://opensource.com/life/16/10/introduction-linux-filesystems)

[Linux Foundation: The Filesystem Hierarchy Standard](http://refspecs.linuxfoundation.org/fhs.shtml)

[Memory Management: Swap space](https://linux.die.net/sag/memory-management.html)

[All about Linux swap space](https://www.linux.com/news/all-about-linux-swap-space)

[Arch Wiki: Swap space & systemd, CML tools](https://wiki.archlinux.org/index.php/Swap)

[Opensource.com: Everything is a file](https://opensource.com/life/15/9/everything-is-a-file)

[Joe Collins: Learning the Linux File System](https://youtu.be/HIXzJ3Rz9po?list=PLTXMX1FE5Hj4q0078_U4iP7JnEC8LPQaP)

[Joe Collins: Partition Schemes, Swap Space and File Fragmentation](https://youtu.be/1OEidskpcC0)

[Joe Collins: Advanced Drive Partitioning Schemes for Linux](https://youtu.be/DwqP_4vlOP4)

[The Linux Foundation: Introduction to Memory Management in Linux](https://youtu.be/7aONIVSXiJ8)

[THe Linux Foundation: Introduction to Memory Management in Linux by Alan Ott](https://youtu.be/EWwfMM2AW9g)

[Joe Collins: Linux Talk | Linux Memory Management](https://youtu.be/WeujdYCRrYM)


# 102.2 Install a boot manager
Description: Candidates should be able to select, install and configure a boot manager.

Key Knowledge Areas:
Providing alternative boot locations and backup boot options
Install and configure a boot loader such as GRUB Legacy
Perform basic configuration changes for GRUB 2
Interact with the boot loader

The following is a partial list of the used files, terms and utilities:

    menu.lst, grub.cfg and grub.conf
    grub-install
    grub-mkconfig
    MBR

[IBM: Install a boot manager](https://www.ibm.com/developerworks/library/l-lpic1-102-2/)

[UrbanPenguin: Installing GRUB](https://youtu.be/WRgvglN6a_o?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[UrbanPenguin: Basic configuration of GRUB2 on Red Hat Enterprise Linux 7](https://youtu.be/FjnT6utpeq4?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Opensource.com: An introduction to the Linux boot and startup processes](https://opensource.com/article/17/2/linux-boot-and-startup)

[Opensource.com: An introduction to GRUB2 configuration for your Linux machine](https://opensource.com/article/17/3/introduction-grub2-configuration-linux)

[Geek Blog: Fix Your MBR After Deleting Linux](https://youtu.be/p2vrtOLBhJ4)

# 102.3 Manage shared libraries
Description: Candidates should be able to determine the shared libraries that executable programs depend on and install them when necessary.

Key Knowledge Areas:
Identify shared libraries
Identify the typical locations of system libraries
Load shared libraries

Terms and Utilities:

    ldd
    ldconfig
    /etc/ld.so.conf
    LD_LIBRARY_PATH

[IBM: Manage shared libraries](https://www.ibm.com/developerworks/library/l-lpic1-102-3/)

[UrbanPenguin: .SO Shared Object Files in Linux -library modules](https://youtu.be/CqUuNCZMGJU)

# 102.4 Use Debian package management
Description: Candidates should be able to perform package management using the Debian package tools.

Key Knowledge Areas:
Install, upgrade and uninstall Debian binary packages
Find packages containing specific files or libraries which may or may not be installed
Obtain package information like version, content, dependencies, package integrity and installation status (whether or not the package is installed)

Terms and Utilities:

    /etc/apt/sources.list
    dpkg
    dpkg-reconfigure
    apt-get
    apt-cache
    aptitude

[IBM: Debian package management](https://www.ibm.com/developerworks/library/l-lpic1-102-4/)

[UrbanPenguin: Package Management with DPKG and APT](https://youtu.be/f_nn70DWYRo)

[tutorialLinux: Package Management with apt-get](https://youtu.be/8P-Vek7Vtgg?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[GeekBlogTV: Apt-Get Package Manager](https://youtu.be/p0k6Ok-Xuqw)

[TuxDigital: Simplify Your Command-Line with APT instead of apt-get](https://youtu.be/aJZgiy2x5nc?list=PLbFVcOQ-YH_I4-fDcPU4f2L0l7sHBky-8)

[Hak5: Apt vs Apt-Get - HakTip 151 ](https://youtu.be/9jNcjdQxEV8)



# 102.5 Use RPM and YUM package management
Description: Candidates should be able to perform package management using RPM and YUM tools.

Key Knowledge Areas:
Install, re-install, upgrade and remove packages using RPM and YUM
Obtain information on RPM packages such as version, status, dependencies, integrity and signatures
Determine what files a package provides, as well as find which package a specific file comes from

Terms and Utilities:

    rpm
    rpm2cpio
    /etc/yum.conf
    /etc/yum.repos.d/
    yum
    yumdownloader

[IBM: RPM and YUM package management](https://www.ibm.com/developerworks/library/l-lpic1-102-5/)

[UrbanPenguin: Using rpm2cpio](https://youtu.be/ebmcjnGKC_U?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[UrbanPenguin: Package Management with RPM and YUM](https://youtu.be/pPRLLcF7KRU?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[GeekBlogTV: YUM Package Manager](https://youtu.be/OIQipGY6SKQ)

# Installing Software RPM & Debian

[Installing new software](https://linux.die.net/Intro-Linux/sect_07_06.html)

## Snap Packages

[TuxDigital: Ubuntu Snappy and Snap Packages](https://youtu.be/0ApRUndiXKU?list=PLbFVcOQ-YH_I4-fDcPU4f2L0l7sHBky-8)

[Joe Collins: An Introduction To Snap Packages for Linux](https://youtu.be/j40tNL3t4gw)


------

## Installing from Source

[Jason Wertz: The Basics of Installing Software from Source in Linux](https://youtu.be/8PPsRowfJKA?list=PLHE8wkAai4cpXWVhQw4vU0GOQ98NUzrnC)

[tutorialLinux: How to Compile Software Yourself for Ubuntu](https://youtu.be/uRQ4QBegur8)