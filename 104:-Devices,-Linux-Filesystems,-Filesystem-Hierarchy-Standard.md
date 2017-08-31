# 104.1 Create partitions and filesystems

Description: Candidates should be able to configure disk partitions and then create filesystems on media such as hard disks. This includes the handling of swap partitions.

Key Knowledge Areas:
Manage MBR partition tables
Use various mkfs commands to create various filesystems such as:
    ext2/ext3/ext4
    XFS
    VFAT
    Awareness of ReiserFS and Btrfs
    Basic knowledge of gdisk and parted with GPT

Terms and Utilities:

    fdisk
    gdisk
    parted
    mkfs
    mkswap

[IBM: Create partitions and filesystems](https://www.ibm.com/developerworks/library/l-lpic1-104-1/index.html) 

[tutorialLinux: Linux File Types](https://youtu.be/EDgkcvOoY8A?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[Joe Collins: Working with Drives and Filesystems](https://youtu.be/JBRFEvsvQPQ?list=PLTXMX1FE5Hj4q0078_U4iP7JnEC8LPQaP)

[Partitions and MBR](https://linux.die.net/sag/partitions.html) ,pre systemd

[Using Disks and Other Storage Media](https://linux.die.net/sag/disk-usage.html) ,pre systemd

[About Logical Volume Management (LVM)](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/aboutlvm.html)

# 104.2 Maintain the integrity of filesystems

Description: Candidates should be able to maintain a standard filesystem, as well as the extra data associated with a journaling filesystem.

Key Knowledge Areas:
Verify the integrity of filesystems
Monitor free space and inodes
Repair simple filesystem problems

Terms and Utilities:

    du
    df
    fsck
    e2fsck
    mke2fs
    debugfs
    dumpe2fs
    tune2fs
    XFS tools (such as xfs_metadump and xfs_info)

 
[IBM: Maintain the integrity of filesystems](https://www.ibm.com/developerworks/library/l-lpic1-104-2/index.html)

[Jason Wertz:  Basics of Working With Storage Devices in Linux](https://youtu.be/TQ5m6TgzWx0)

[Checking filesystem integrity with fsck](https://linux.die.net/sag/filesystems.html#FSCK) ,pre systemd

# 104.3 Control mounting and unmounting of filesystems

Description: Candidates should be able to configure the mounting of a filesystem.

Key Knowledge Areas:
Manually mount and unmount filesystems
Configure filesystem mounting on bootup
Configure user mountable removable filesystems

Terms and Utilities:

    /etc/fstab
    /media/
    mount
    umount

[IBM: Control mounting and unmounting of filesystems](https://www.ibm.com/developerworks/library/l-lpic1-104-3/index.html)

[Jason Wertz: Mounting Drives](https://youtu.be/AH9LEr3k5T4)

[The /etc/fstab file determines where file systems are to be mounted](http://www.linuxfromscratch.org/lfs/view/stable/chapter08/fstab.html)
 
# 104.4 Manage disk quotas

Description: Candidates should be able to manage disk quotas for users.

Key Knowledge Areas:
Set up a disk quota for a filesystem
Edit, check and generate user quota reports

Terms and Utilities:

    quota
    edquota
    repquota
    quotaon

[IBM: Manage disk quotas](https://www.ibm.com/developerworks/library/l-lpic1-104-4/index.html) 

[5 Steps to Setup User and Group Disk Quota on UNIX/Linux](http://www.thegeekstuff.com/2010/07/disk-quota/)

[Digital Ocean: How To Enable User and Group Quotas](https://www.digitalocean.com/community/tutorials/how-to-enable-user-and-group-quotas)

# 104.5 Manage file permissions and ownership

Description: Candidates should be able to control file access through the proper use of permissions and ownerships.

Manage access permissions on regular and special files as well as directories
Use access modes such as suid, sgid and the sticky bit to maintain security
Know how to change the file creation mask
Use the group field to grant file access to group members

Terms and Utilities:

    chmod
    umask
    chown
    chgrp

[IBM: Manage file permissions and ownership](https://www.ibm.com/developerworks/library/l-lpic1-104-5/index.html)

[UrbanPenguin: File Permissions and Ownership](https://youtu.be/1QNshNdiLoA)

[Joe Collins: Linux File Types and File Permissions](https://youtu.be/SdgiYoOi0CY)

[tutorialLinux: File Permissions](https://youtu.be/8SkN7UofOww?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[Steven Gordon -File Permissions: groups, chown, chgrp, chmod](https://youtu.be/7qppegxHG7k)

[Command Line Basics: Dealing with Permissions](https://youtu.be/7411tBzgbXo)

[Linux Leech: Permissions explained- symbolic permissions and chmod - part 1](https://youtu.be/OOhrUcm0Chc)

[Linux Leech: Permissions explained - part 2 directory permissions](https://youtu.be/481qUGt8pe4)

[Linux Leech: Permissions explained part 3 - octal and numerical permissions](https://youtu.be/nd2OJEFMdho)


# 104.6 Create and change hard and symbolic links

Description: Candidates should be able to create and manage hard and symbolic links to a file.

Key Knowledge Areas:
Create links
Identify hard and/or soft links
Copying versus linking files
Use links to support system administration tasks

Terms and Utilities:

    ln
    ls

[IBM: Create and change hard and symbolic links](https://www.ibm.com/developerworks/library/l-lpic1-104-6/index.html)
 
[Command Line Basics: Creating Symbolic Links](https://youtu.be/Yr5VccRQoq0)

[Opensource.com :A user's guide to links in the Linux filesystem](https://opensource.com/article/17/6/linking-linux-filesystem)

[BeginLinuxGuru: Hard Links and Symbolic Links](https://youtu.be/rQpT0bRpV3Y)

# 104.7 Find system files and place files in the correct location

Description: Candidates should be thoroughly familiar with the Filesystem Hierarchy Standard (FHS), including typical file locations and directory classifications.

Key Knowledge Areas:
Understand the correct locations of files under the FHS
Find files and commands on a Linux system
Know the location and purpose of important file and directories as defined in the FHS

Terms and Utilities:

    find
    locate
    updatedb
    whereis
    which
    type
    /etc/updatedb.conf

[IBM: Find and place system files](https://www.ibm.com/developerworks/library/l-lpic1-104-7/index.html)

[UrbanPenguin: Using the type command](https://youtu.be/pchkAsKaWvs)

[UrbanPenguin:  .SO Shared Object Files in Linux - library modules](https://youtu.be/CqUuNCZMGJU)

tutorial Linux: Filesystem - aka the directory structure

   * [Purpose and Absolute/Relative Pathnames](https://youtu.be/ar37viZGQwk?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

   * [Filesystem Layout Overview: details /bin, /etc, /var, /tmp, etc](https://youtu.be/svh8sSuz5BI?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

   * [Filesystem Layout: what's traditionally kept in all the directories hanging on root](https://youtu.be/TG5YJe9camA?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[Command Line Basics: Finding Files](https://youtu.be/v7ZidbhkccU)


-------

## RAID

[Joe Collins: An Introduction to RAID](https://youtu.be/6uhet7sT5FQ)

[About RAID](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/raid.html)

-----

## Files and the file system

[About files and the file system](https://linux.die.net/Intro-Linux/chap_03.html)

[commands : Files and the file system](https://linux.die.net/Intro-Linux/sect_03_05.html)

------

# Exercises on files and the file system

[Partitions, paths, tour the system, manipulating files and file permissions](https://linux.die.net/Intro-Linux/sect_03_06.html)



