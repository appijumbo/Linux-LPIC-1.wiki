# 108.1 Maintain system time

Description: Candidates should be able to properly maintain the system time and synchronize the clock via NTP.

Key Knowledge Areas:

Set the system date and time
Set the hardware clock to the correct time in UTC
Configure the correct timezone
Basic NTP configuration
Knowledge of using the pool.ntp.org service
Awareness of the ntpq command

Terms and Utilities:

    /usr/share/zoneinfo/
    /etc/timezone
    /etc/localtime
    /etc/ntp.conf
    date
    hwclock
    ntpd
    ntpdate
    pool.ntp.org


[UrbanPenguin: Maintain system time](https://youtu.be/yE8swdU34IU?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)
 
# 108.2 System logging

Description: Candidates should be able to configure the syslog daemon. This objective also includes configuring the logging daemon to send log output to a central log server or accept log output as a central log server. Use of the systemd journal subsystem is covered. Also, awareness of rsyslog and syslog-ng as alternative logging systems is included.

Key Knowledge Areas:

Configuration of the syslog daemon
Understanding of standard facilities, priorities and actions
Configuration of logrotate
Awareness of rsyslog and syslog-ng

Terms and Utilities:

    syslog.conf
    syslogd
    klogd
    /var/log/
    logger
    logrotate
    /etc/logrotate.conf
    /etc/logrotate.d/
    journalctl
    /etc/systemd/journald.conf
    /var/log/journal/

[UrbanPenguin: System logging](https://youtu.be/-o7MiUCDBk4?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)
 
# 108.3 Mail Transfer Agent (MTA) basics

Description: Candidates should be aware of the commonly available MTA programs and be able to perform basic forward and alias configuration on a client host. Other configuration files are not covered.

Key Knowledge Areas:

Create e-mail aliases
Configure e-mail forwarding
Knowledge of commonly available MTA programs (postfix, sendmail, qmail, exim) (no configuration)

Terms and Utilities:

    ~/.forward
    sendmail emulation layer commands
    newaliases
    mail
    mailq
    postfix
    sendmail
    exim
    qmail

[UrbanPenguin: Mail transfer agents MTA basics](https://youtu.be/2lhCs50Mdic)

# 108.4 Manage printers and printing

Description: Candidates should be able to manage print queues and user print jobs using CUPS and the LPD compatibility interface.

Key Knowledge Areas:

Basic CUPS configuration (for local and remote printers)
Manage user print queues
Troubleshoot general printing problems
Add and remove jobs from configured printer queues

Terms and Utilities:

    CUPS configuration files, tools and utilities
    /etc/cups/
    lpd legacy interface (lpr, lprm, lpq)

[UrbanPenguin: Printing](https://youtu.be/6M4oGNn9cVc?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)