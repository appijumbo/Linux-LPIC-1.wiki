# 110.1 Perform security administration tasks

Description: Candidates should know how to review system configuration to ensure host security in accordance with local security policies.

Key Knowledge Areas:

Audit a system to find files with the suid/sgid bit set
Set or change user passwords and password aging information
Being able to use nmap and netstat to discover open ports on a system
Set up limits on user logins, processes and memory usage
Determine which users have logged in to the system or are currently logged in
Basic sudo configuration and usage

Terms and Utilities:

    find
    passwd
    fuser
    lsof
    nmap
    chage
    netstat
    sudo
    /etc/sudoers
    su
    usermod
    ulimit
    who, w, last

[UrbanPenguin: Security Administration](https://youtu.be/M3RTTi0eyhA)

[UrbanPenguin: Audit logins using last](https://youtu.be/oWgmUToTYjc?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Steve Gordon - Users: whoami, /etc/passwd, /etc/shadow, su, sudo](https://youtu.be/788Q8ighwd8)
 
[Steven Gordon - ifconfig, ethtool, arp, netstat](https://youtu.be/511onkvdmUg)


# 110.2 Setup host security

Description: Candidates should know how to set up a basic level of host security.

Key Knowledge Areas:

Awareness of shadow passwords and how they work
Turn off network services not in use
Understand the role of TCP wrappers

Terms and Utilities:

    /etc/nologin
    /etc/passwd
    /etc/shadow
    /etc/xinetd.d/
    /etc/xinetd.conf
    /etc/inetd.d/
    /etc/inetd.conf
    /etc/inittab
    /etc/init.d/
    /etc/hosts.allow
    /etc/hosts.deny

[UrbanPenguin: Setup host security](https://youtu.be/VU3-utWYOXM)

# 110.3 Securing data with encryption

Description: The candidate should be able to use public key techniques to secure data and communication.

Key Knowledge Areas:

Perform basic OpenSSH 2 client configuration and usage
Understand the role of OpenSSH 2 server host keys
Perform basic GnuPG configuration, usage and revocation
Understand SSH port tunnels (including X11 tunnels)

Terms and Utilities:

    ssh
    ssh-keygen
    ssh-agent
    ssh-add
    ~/.ssh/id_rsa and id_rsa.pub
    ~/.ssh/id_dsa and id_dsa.pub
    /etc/ssh/ssh_host_rsa_key and ssh_host_rsa_key.pub
    /etc/ssh/ssh_host_dsa_key and ssh_host_dsa_key.pub
    ~/.ssh/authorized_keys
    ssh_known_hosts
    gpg
    ~/.gnupg/

[UrbanPenguin: Securing data with encryption](https://youtu.be/Ltfz9fs_ZOc?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Steven Gordon - wget, ssh, nc](https://youtu.be/vxFjGuBej9g)

[Command Line Basics 6: Using SSH and SCP](https://youtu.be/rm6pewTcSro)

[tutorialLinux: SSH: The Absolute Basics](https://youtu.be/rfYZR6opTVg)

[tutorialLinux: SSH: Setting up](https://youtu.be/n9QBoXKot40)

[tutorialLinux: SSH: Browse the Web Safely](https://youtu.be/__VASPeU82Q)

[Joe Collins:  Use SSH and SCP to Manage Lots of Linux Machines](https://youtu.be/KzSYG0Tah7E?list=PLTXMX1FE5Hj4q0078_U4iP7JnEC8LPQaP)

[Joe Collins: How To Use SSH Remote Login](https://youtu.be/lLyjnuWVqMk)

[Quidsup:  How to use SSH in Ubuntu](https://youtu.be/LWr6VCgLxBs)

[Hak5: SSH - from symmetric and asymmetric to block and stream ciphers](https://youtu.be/_e6wBBZAjJM?list=PLW5y1tjAOzI3IjZWkI4Qh0GP2bPTTF83a)

[Passwords in Unix, One-Time-Passwords and 2 Factor Authentication, Hak5 1114 part1](https://youtu.be/hbTKYNGnDjo)

[SSH Server Configuration for Yubikey One-Time-Passwords, Hak5 1114 part2](https://youtu.be/Zzoby_Qc_XI?list=PLW5y1tjAOzI3IjZWkI4Qh0GP2bPTTF83a)

[Hak5 - Emails: GatewayPorts, Known_Hosts and Win-SSH, Hak5 1114 part3](https://youtu.be/pl4EvDSiFPs?list=PLW5y1tjAOzI3IjZWkI4Qh0GP2bPTTF83a)

[Hak5 - Setup SSH Key Pairs in Linux, Hak5 1110 part3](https://youtu.be/ougAC38QCTY?list=PLW5y1tjAOzI3IjZWkI4Qh0GP2bPTTF83a)

[Hak5 - Configuring an OpenSSH Server in Linux, Hak5 1109.3](https://youtu.be/yP0asZEIwN8)

[Hak5 - SSH Protocol Layers and Public Key Authentication, Hak5 1109.1](https://youtu.be/S-G9yaxw0rc?list=PLW5y1tjAOzI3IjZWkI4Qh0GP2bPTTF83a)

[Hak5 - SSH Tunneling with Proxychains, Hak5 1119 part1](https://youtu.be/Wuu_n0Pvbsk)

[Hak5 - SSH Tunneling with Proxychains, Hak5 1119 part2](https://youtu.be/TEuus9-nXNY?list=PLW5y1tjAOzI3IjZWkI4Qh0GP2bPTTF83a)

[Hak5 - SSH Tunneling with Proxychains, Hak5 1119 part3](https://youtu.be/zQn0kxR073I)


-----

## Firewall

[Joe Collins: Anti-Virus and Firewall Software for Linux](https://youtu.be/4Ofj2hBlo3Q)

[Joe Collins: Linux Tip | Setup a Simple Firewall](https://youtu.be/0fsFZnNlV2E?list=PLTXMX1FE5Hj5VXTRzXZlfpLSGuxgpn-OB)

[Quidsup: Uncomplicated Firewall UFW / GUFW Setup Guide for Ubuntu](https://youtu.be/zp0tg6popQ0)


------

## Linux Desktop Security

[Joe Collins: Mr. Desktop & Mr. Server Episode 3 | Linux Security Tips](https://youtu.be/bYSB-oCbNLc)

Discussion on

 Vulnerably vs a virus/trojan/root like - an unwanted program

* Linux hardening - Flash / Java & Updating the kernel and other libraries ,Ghostery and adblock

* Firewalls - software and hardware

* Installing an additional router and connecting your devices to that NOT the provided ISP one that they can log into

* Hardening router by using programs like OpenWRT and DD-WRT mention PFSense and MikroTik

* Password security using LastPass and/or KeePass + SeaHorse

* Keys should have passwords assigned for added protection

* IoT of many insecure devices

* VPN technology using client programs or setting up at the router

* Encryption like gpg and openpgp 






