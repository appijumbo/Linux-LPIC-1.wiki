# 101.1 Determine and configure hardware settings
Description: Candidates should be able to determine and configure fundamental system hardware.

Key Knowledge Areas:
Tools and utilities to list various hardware information (e.g. lsusb, lspci, etc.)
Tools and utilities to manipulate USB devices
 Conceptual understanding of sysfs, udev, dbus

The following is a partial list of the used files, terms and utilities:

    /sys/
    /proc/
    /dev/
    modprobe
    lsmod
    lspci
    lsusb

[IBM: Configure hardware settings](https://www.ibm.com/developerworks/library/l-lpic1-101-1/)

[Access the Linux kernel using the /proc filesystem](https://www.ibm.com/developerworks/library/l-proc/l-proc-pdf.pdf)

[askUbuntu: What's the “/sys” directory for?](https://askubuntu.com/questions/720471/whats-the-sys-directory-for)

[Wikipedia: pseudo or synthetic file systems eg /proc /sys](https://en.wikipedia.org/wiki/Synthetic_file_system)

[Wikipedia: /sys or sysfs](https://en.wikipedia.org/wiki/Sysfs)

[Wikipedia: /dev or Device file](https://en.wikipedia.org/wiki/Device_file)

[The /dev directory](http://www.tldp.org/LDP/sag/html/dev-fs.html)

[The /proc filesystem](http://www.tldp.org/LDP/sag/html/proc-fs.html)

[Linux Foundation: Discover the possibilities of the /proc directory](https://www.linux.com/news/discover-possibilities-proc-directory)

[Advanced Linux Programming: The /proc system](http://advancedlinuxprogramming.com/alp-folder/alp-ch07-proc-filesystem.pdf)

[Linux Journal: Understanding /dev](http://www.linuxjournal.com/article/2597)

[Unix stack exchange: What is the difference between procfs and sysfs?](https://unix.stackexchange.com/questions/4884/what-is-the-difference-between-procfs-and-sysfs)

[UrbanPenguin: Understanding /proc/interrupts](https://youtu.be/ax0O-hdjhz4?t=30s)

[UrbanPenguin: IOPORTS and DMA files on Linux](https://youtu.be/z750pFM-kP0?t=34s)

[UrbanPenguin: Hardware and Drivers in Linux](https://youtu.be/YMEzt9SGqPU?t=30s)

[UrbanPenguin: Understanding Linux processes within slash proc](https://youtu.be/Njg2BBss7tQ?t=30s)

[Joe Collins: Linux Tip | Troubleshooting Hardware Problems](https://youtu.be/tolwNquHk8A)

[Overview of the Directory Tree /etc /dev /usr /var /proc](https://linux.die.net/sag/dir-tree-overview.html)

[The /usr Versus /usr/local Debate](http://www.linuxfromscratch.org/blfs/view/svn/introduction/position.html)

[modprobe](https://linux.die.net/man/8/modprobe)

[modprob.d](https://linux.die.net/man/5/modprobe.d) ,--note the ' .d '

[The Linux Foundation: Find USB device details in Linux/Unix using lsusb command](https://www.linux.com/blog/find-usb-device-details-linuxunix-using-lsusb-command)
 
# 101.2 Boot the system
Description: Candidates should be able to guide the system through the booting process.

Key Knowledge Areas:
Provide common commands to the boot loader and options to the kernel at boot time
Demonstrate knowledge of the boot sequence from BIOS to boot completion
Understanding of SysVinit and systemd
 Awareness of Upstart
 Check boot events in the log files

Terms and Utilities:

    dmesg
    BIOS
    bootloader
    kernel
    initramfs
    init
    SysVinit
    systemd


[IBM: Boot the system](https://www.ibm.com/developerworks/linux/library/l-lpic1-101-2/index.html)

[UrbanPenguin: Booting a Linux system](https://youtu.be/KwhsBCZqKUM?t=30s)

[Introduction to init:  the /etc/inittab file and runlevels](https://linux.die.net/sag/init-intro.html)

[Boot process: Init, shutdown and GRUB](https://linux.die.net/Intro-Linux/sect_04_02.html)

[Arch Wiki: GRUB — the next generation of the GRand Unified Bootloader](https://wiki.archlinux.org/index.php/GRUB)

[Logging In And Out](https://linux.die.net/sag/log-in-and-out.html), pre systemd

[dmesg](https://linux.die.net/man/8/dmesg)

[BIOS -1](https://www.computerhope.com/jargon/b/bios.htm)

[BIOS -2](https://en.wikipedia.org/wiki/BIOS)

[Jason Wertz: Basics of the Linux Boot Process](https://youtu.be/yeMA7AJFtb8)

[Joe Collins: Mr. Desktop & Mr. Server Episode 6 | Using systemd](https://youtu.be/2jyIUwfTWq8)

[Boots And Shutdowns](https://linux.die.net/sag/boots-and-shutdowns.html), pre systemd

[System V is the classic boot process](http://www.linuxfromscratch.org/lfs/view/stable/chapter07/introduction.html)

[System V Bootscript Usage and Configuration](http://www.linuxfromscratch.org/lfs/view/stable/chapter07/usage.html)

[Systemd](https://wiki.archlinux.org/index.php/Systemd)

[systemd FAQ](https://wiki.archlinux.org/index.php/Systemd_FAQ)

[BeginLinuxGuru: systemd Basics - the "systemctl poweroff" and "systemctl reboot" commands](https://youtu.be/AEvyaObN2g8)

[initramfs -1](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/initramfs.html)

[initrafms -2](https://wiki.ubuntu.com/Initramfs)

[initramfs -3](https://www.kernel.org/doc/Documentation/filesystems/ramfs-rootfs-initramfs.txt)

[Using GRUB to Set Up the Boot Process](http://www.linuxfromscratch.org/lfs/view/stable/chapter08/grub.html)

# 101.3 Change runlevels / boot targets and shutdown or reboot system
Description: Candidates should be able to manage the SysVinit runlevel or systemd boot target of the system. This objective includes changing to single user mode, shutdown or rebooting the system. Candidates should be able to alert users before switching runlevels / boot targets and properly terminate processes. This objective also includes setting the default SysVinit runlevel or systemd boot target. It also includes awareness of Upstart as an alternative to SysVinit or systemd.

Key Knowledge Areas:
Set the default runlevel or boot target
Change between runlevels / boot targets including single user mode
Shutdown and reboot from the command line
Alert users before switching runlevels / boot targets or other major system events
Properly terminate processes

Terms and Utilities:

    /etc/inittab
    shutdown
    init
    /etc/init.d/
    telinit
    systemd
    systemctl
    /etc/systemd/
    /usr/lib/systemd/
    wall

[IBM: Runlevels, boot targets, shutdown, and reboot](https://www.ibm.com/developerworks/linux/library/l-lpic1-101-3/index.html)

[UrbanPenguin: Changing Run Levels](https://youtu.be/qnKWA0vs27Q?t=30s)

[UrbanPenguin: Using the shutdown command](https://youtu.be/_ix0lLByIuk?t=30s)

[RHEL7 Managing systemd runlevels](https://youtu.be/jbYucYX1WwM)

[BeginLinuxGuru: systemd Basics - Targets vs. Runlevels](https://youtu.be/10Ijrc9k71g)

[shutdown](https://linux.die.net/man/8/shutdown)

[Shutting Down/Rebooting the System -{pre systemd}](https://linux.die.net/Linux-CLI/shutting-down.html)

[runlevel -  /etc/init.d/rc scripts](https://linux.die.net/man/7/runlevel)

[/etc/inittab](https://linux.die.net/man/5/inittab)

[init](https://linux.die.net/man/8/init)

[telinit](https://linux.die.net/man/8/telinit)

[Systemd  -Freedesktop.org](https://www.freedesktop.org/wiki/Software/systemd/)

[Why systemd? : Systemd vs init comparison](http://0pointer.de/blog/projects/why.html)

[Understanding and Using Systemd](https://www.linux.com/learn/understanding-and-using-systemd)

[Systemd  -Arch Wiki](https://wiki.archlinux.org/index.php/systemd)

[Systemd FAQ - Arch Wiki](https://wiki.archlinux.org/index.php/Systemd_FAQ)

[BeginLinuxGuru: why systemd, shutdown & reboot, daemon management, target vs runlevels](https://www.youtube.com/playlist?list=PL6IQ3nFZzWfpKKWfZMRxiuEBwqQBwjzS1)
