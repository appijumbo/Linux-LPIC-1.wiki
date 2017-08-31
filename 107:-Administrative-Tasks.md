# 107.1 Manage user and group accounts and related system files

Description: Candidates should be able to add, remove, suspend and change user accounts.

Key Knowledge Areas:

Add, modify and remove users and groups
Manage user/group info in password/group databases
Create and manage special purpose and limited accounts

Terms and Utilities:

    /etc/passwd
    /etc/shadow
    /etc/group
    /etc/skel/
    chage
    getent
    groupadd
    groupdel
    groupmod
    passwd
    useradd
    userdel
    usermod


[IBM: Manage user and group accounts and related system files](https://www.ibm.com/developerworks/library/l-lpic1-107-1/index.html) 

[UrbanPenguin: Managing Users and Groups](https://youtu.be/BvScm5rffIc?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[BeginLinuxGuru: Linux user account configuration files](https://youtu.be/jvS5oQ5xDKo)

[BeginLinuxGuru: Create Linux user accounts on Red Hat Linux distros](https://youtu.be/yFZQZDsngnI)

[BeginLinuxGuru: Adding User Accounts on Non-Red Hat Systems](https://youtu.be/qyOuq_cb_7s)

[BeginLinuxGuru: User Management Utilities Common to All Linux Distros](https://youtu.be/DziEV4DwD7M)

[Managing user accounts](https://linux.die.net/sag/managing-users.html)

[systemd/User](https://wiki.archlinux.org/index.php/Systemd/User)

[About System Users and Groups](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/users.html)

[Configuring for Adding Users](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/skel.html)

[tutorialLinux: Basic Linux Access Control](https://youtu.be/WhCIuGjhH-0?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[tutorialLinux: useradd, userdel, and usermod](https://youtu.be/UN1QB5BIvps)

# 107.2 Automate system administration tasks by scheduling jobs

Description: Candidates should be able to use cron or anacron to run jobs at regular intervals and to use at to run jobs at a specific time.

Key Knowledge Areas:

Manage cron and at jobs
Configure user access to cron and at services
Configure anacron

Terms and Utilities:

    /etc/cron.{d,daily,hourly,monthly,weekly}/
    /etc/at.deny
    /etc/at.allow
    /etc/crontab
    /etc/cron.allow
    /etc/cron.deny
    /var/spool/cron/
    crontab
    at
    atq
    atrm
    anacron
    /etc/anacrontab

[IBM: Automate system administration tasks by scheduling jobs](https://www.ibm.com/developerworks/library/l-lpic1-107-2/index.html)

[Scheduling Processes:  sleep, at, cron and crontab](https://linux.die.net/Intro-Linux/sect_04_04.html)

[systemd/Timers](https://wiki.archlinux.org/index.php/Systemd/Timers)
 
[Joe Collins:  Mr. Desktop & Mr. Server Episode 7 | Set a Scheduled systemd Job](https://youtu.be/jXDeIJTSnHo)

[Joe Collins: Linux Tip | How To Automate Tasks using Cron](https://youtu.be/bizxL_CA6J8)

[Joe Collins:  Linux Tip | How to Schedule Tasks with Anacron](https://youtu.be/41Lay6ZPtRQ)

[Linux Leech: CRON - task scheduling in linux](https://youtu.be/ljgvo2jM234)

[UrbanPenguin: Scheduling tasks with cron](https://youtu.be/yBkJQKinZKY)

[UrbanPenguin: LPIC-1 102 Scheduling tasks with `at`](https://youtu.be/cf-oUCobxiM)

[tutorialLinux:  Linux Basics -- Scheduling Tasks with Cron](https://youtu.be/8j0SWYNglcw)

[Jason Wertz:  Scheduling Jobs in Linux](https://youtu.be/z3EDu_IP8v8?list=PLHE8wkAai4cpXWVhQw4vU0GOQ98NUzrnC)

[systemd/Timers](https://wiki.archlinux.org/index.php/Systemd/Timers)

# 107.3 Localisation and internationalisation

Description: Candidates should be able to localize a system in a different language than English. As well, an understanding of why LANG=C is useful when scripting.

Key Knowledge Areas:

Configure locale settings and environment variables
Configure timezone settings and environment variables

Terms and Utilities:

    /etc/timezone
    /etc/localtime
    /usr/share/zoneinfo/
    LC_*
    LC_ALL
    LANG
    TZ
    /usr/bin/locale
    tzselect
    timedatectl
    date
    iconv
    UTF-8
    ISO-8859
    ASCII
    Unicode

[IBM: Localisation and internationalisation](https://www.ibm.com/developerworks/library/l-lpic1-107-3/index.html)

[UrbanPenguin:  Localisation and internationalisation](https://youtu.be/2DuIF--UEF0?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Keeping Time: ](https://linux.die.net/sag/keeping-time.html)
