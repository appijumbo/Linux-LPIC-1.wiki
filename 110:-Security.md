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


[Steven Gordon - wget, ssh, nc](https://youtu.be/vxFjGuBej9g)