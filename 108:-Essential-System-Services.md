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

[Arch Wiki: Time, setting it etc](https://wiki.archlinux.org/index.php/Time)

[Arch Wiki: UTC in Ubuntu](https://wiki.archlinux.org/index.php/Time#UTC_in_Ubuntu)
 
[date](https://linux.die.net/man/1/date)

[hwclock](https://linux.die.net/man/8/hwclock)

[ntpd](https://linux.die.net/man/8/ntpd)

[ntpdate](https://linux.die.net/man/8/ntpdate)

[pool.ntp.org project is a big virtual cluster of timeservers](http://www.pool.ntp.org/en/)

[timezone](https://linux.die.net/man/3/timezone)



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

[syslog.conf](https://linux.die.net/man/5/syslog.conf)

[syslogd](https://linux.die.net/man/8/syslogd)

[klogd](https://linux.die.net/man/8/klogd)

[logger](https://linux.die.net/man/1/logger)

[logrotate](https://linux.die.net/man/8/logrotate)
 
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

[mail servers, POP3, IMAP SMTP Mail user-agents](https://linux.die.net/Intro-Linux/sect_10_04.html#sect_10_04_02)

[Postfix -  fast, secure and sendmail compatible](https://wiki.archlinux.org/index.php/Postfix)

[Arch Wiki: mailman 2](https://wiki.archlinux.org/index.php/Mailman]

[Arch wiki: Sendmail, the classic SMTP server](https://wiki.archlinux.org/index.php/Sendmail)

[Arch Wiki: Exim, an SMTP server for Linux/UNIX-like systems](https://wiki.archlinux.org/index.php/Exim)

[exim](https://linux.die.net/man/8/exim)

[mail -1](https://linux.die.net/man/1/mail)

[postfix](https://linux.die.net/man/1/postfix)

[newalias -1](https://www.computerhope.com/unix/unewalia.htm)

[newalias -2](https://linux.die.net/man/1/newaliases.postfix)

[newaliases -sendmail](https://linux.die.net/man/1/newaliases.sendmail)

[sendmail -1](https://www.computerhope.com/unix/usendmai.htm)

[sendmail -2](https://linux.die.net/man/8/sendmail.sendmail)

[mailq  -sendmail](https://linux.die.net/man/1/mailq.sendmail)


[How email works - MTA, MDA, MUA](http://ccm.net/contents/116-how-email-works-mta-mda-mua)

[What is a mail transfer agent, a mail delivery agent, and a mail user agent?](https://www.quora.com/What-is-a-mail-transfer-agent-a-mail-delivery-agent-and-a-mail-user-agent)

[6 Best Mail Transfer Agents (MTA's) for Linux](https://www.tecmint.com/best-mail-transfer-agents-mta-for-linux/)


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

[Ubuntu documentation: CUPS - Print Server guide](https://help.ubuntu.com/lts/serverguide/cups.html)

[localhost 631 CUPS Web Printing via Command Line](http://localhost:631/admin) Note: Ensure your firewall isnt blocking port 631 **sudo ufw status verbose** should show 631.  In order to perform administrative tasks via the web interface, you must either have the root account enabled on your server, or authenticate as a user in the lpadmin group. For security reasons, CUPS won't authenticate a user that doesn't have a password.

To add a user to the lpadmin group, run at the terminal prompt:

**sudo usermod -aG lpadmin username**


[Add a Printer On Linux With CUPS Web Utility](https://www.linux.com/blog/add-printer-linux-cups-web-utility)

[Printers and printing](https://linux.die.net/Intro-Linux/chap_08.html)

[cupsd.conf](https://linux.die.net/man/5/cupsd.conf)

[Arch wiki: CUPS](https://wiki.archlinux.org/index.php/CUPS)

[Arch Wiki: Installing CUPS printer via command line](https://wiki.archlinux.org/index.php/CUPS#CLI_tools)

[Arch Wiki: CUPS/Printer-specific problems](https://wiki.archlinux.org/index.php/CUPS/Printer-specific_problems)

[lpq -1](https://www.computerhope.com/unix/ulpq.htm)

[lpq -2](https://linux.die.net/man/1/lpq-cups)

[lpr -1](https://www.computerhope.com/unix/ulpr.htm)

[lpr -2](https://linux.die.net/man/1/lpr-cups)

[lprm -1](https://www.computerhope.com/unix/ulprm.htm)

[lprm -2](https://linux.die.net/man/1/lprm-cups)

[lpstat -1](https://www.computerhope.com/unix/ulpstat.htm)

[lpstat -2](https://linux.die.net/man/1/lpstat-cups)

----
### Printing exercises

[Configuring and testing printers](https://linux.die.net/Intro-Linux/sect_08_06.html)