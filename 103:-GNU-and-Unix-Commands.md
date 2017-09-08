# 103.1 Work on the command line
Description: Candidates should be able to interact with shells and commands using the command line. The objective assumes the Bash shell.

Key Knowledge Areas:
Use single shell commands and one line command sequences to perform basic tasks on the command line
Use and modify the shell environment including defining, referencing and exporting environment variables
Use and edit command history
Invoke commands inside and outside the defined path

Terms and Utilities:

    bash
    echo
    env
    export
    pwd
    set
    unset
    man
    uname
    history
    .bash_history

[IBM: The Linux command line](https://www.ibm.com/developerworks/library/l-lpic1-103-1/)

[List of Unix/Linux commands](http://www.linfo.org/command_index.html)

[UrbanPenguin: Linux BASH builtin commands](https://youtu.be/Kv42Beohmyo?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Joe Collins: Beginner's Guide to the Bash Terminal,1hr 15min](https://youtu.be/oxuRxtrO2Ag)

[Bash beginners guide - a comprehensive text site](https://linux.die.net/Bash-Beginners-Guide/)

[Command Line Basics 12: Handy Command Line Shortcuts](https://youtu.be/529xcJxH84E?list=PLVqGqrTs4ZWOhcApSWYIX_rnPMZDAClJa)

-----

[tutorialLinux: Your First 5 Minutes](https://youtu.be/id3DGvljhT4)

*    How to see the current directory in the Linux filesystem

*    How to change directories in Linux -with shortcuts

*    How to see what's inside a directory

*    Bonus: where e-mail addresses came from

*    Where 'root' is on the filesystem

[Linux Sysadmin Basics 02 - Basic Commands](https://youtu.be/Lbh8Bh_SEzU?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

*    pwd, ls, cd, mv, rm, rmdir, touch, mkdir, man

[Linux Sysadmin Basics 02.1 - More Basic](https://youtu.be/ZeZVkA1zjWg?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

* Files: head, tail, tail -f, ln -s

* Shell (bash): ctrl-a beginning of line, ctrl-e end of line, ctrl-r backwards history search, ctrl-c to interrupt, clear, ctrl-d closing connections/terminals, poweroff / init 0 / shutdown -h now

[What's happening on this machine?](https://youtu.be/EbOEqycEFeM?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)
* who's logged in, process resources in use, network exposure -netstat

-----

[Jason Wertz :Path & Command Basics](https://youtu.be/irYWpAZKurA)

[Jason Wertz: Getting Around in Unix - Basics](https://youtu.be/ZcBQ7I3YnOs)

[Jason Wertz: Basics of Getting Help in Linux](https://youtu.be/QSPPGmS-UPA)

[Steven Gordon- Directory Operations: pwd, cd, ls, mkdir, rmdir, TAB autocomplete](https://youtu.be/sHGoJsAEpsM)

[Digital Ocean: How To Read and Set Environmental and Shell Variables](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps)

# 103.2 Process text streams using filters
Description: Candidates should should be able to apply filters to text streams.

Key Knowledge Areas:
Send text files and output streams through text utility filters to modify the output using standard UNIX commands found in the GNU textutils package

Terms and Utilities:

    cat
    cut
    expand
    fmt
    head
    join
    less
    nl
    od
    paste
    pr
    sed
    sort
    split
    tail
    tr
    unexpand
    uniq
    wc

[IBM: Text streams and filters](https://www.ibm.com/developerworks/library/l-lpic1-103-2/)

[UrbanPenguin: 'cat' command](https://youtu.be/x2e4uuDyHQg)

[UrbanPenguin: 'cut' command](https://youtu.be/MbSfHX0RxXU)

[UrbanPenguin: Expand and Unexpand](https://youtu.be/GeJbfP-D2BM)

[UrbanPenguin: Translations with tr](https://youtu.be/RycaWjRB5gw)

[UrbanPenguin: Using cat and od to fault find scripts](https://youtu.be/mSW_35AxHOA?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Steven Gordon- File Operations 1: touch, nano, wc, man](https://youtu.be/Xe72WbxaT8k)

[Steven Gordon- File Operations 2: touch, nano, wc, man](https://youtu.be/_4wO_0m-UMs)

[Jason Wertz: Finding Files: locate, find, which](https://youtu.be/_ZVCbIpHWmE)

[Jason Wertz: Basics of Viewing Files in Linux](https://youtu.be/hQvK5kComDg)

[Unix Commands Tutorial for Beginners: Find, Regular Expression, grep, aw and, sed](https://youtu.be/dp_-LEJ9eh8)

[UrbanPenguin: Using fmt and pr](https://youtu.be/acmJrMXEB1Y?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[UrbanPenguin: Cat, Head, Tail](https://youtu.be/N9ksurobfMU?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[UrbanPenguin: Using split](https://youtu.be/Dx1ABCLgF7c?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[UrbanPenguin: Using Join](https://youtu.be/b3Ybtr6xti4?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[UrbanPenguin: Understanding the Linux Paste Command](https://youtu.be/gZ5fUdR2I8I)

[UrbanPenguin: Learning SED Introduction to SED and cleaning config files](https://youtu.be/jN-zb5EM0cc)

[UrbanPenguin: Using fmt and pr](https://youtu.be/acmJrMXEB1Y)

[UrbanPenguin: Using cat and od to fault find scripts](https://youtu.be/mSW_35AxHOA)

[UrbanPenguin: Cat Head & Tail](https://youtu.be/N9ksurobfMU)

[cat](https://youtu.be/SDuNvlmTQS8)

# 103.3 Perform basic file management
Description: Candidates should be able to use the basic Linux commands to manage files and directories.

Key Knowledge Areas:
Copy, move and remove files and directories individually
Copy multiple files and directories recursively
Remove files and directories recursively
Use simple and advanced wildcard specifications in commands
Using find to locate and act on files based on type, size, or time
Usage of tar, cpio and dd

Terms and Utilities:

    cp
    find
    mkdir
    mv
    ls
    rm
    rmdir
    touch
    tar
    cpio
    dd
    file
    gzip
    gunzip
    bzip2
    xz
    file globbing

[IBM: File and directory management](https://www.ibm.com/developerworks/library/l-lpic1-103-3/)

[UrbanPenguin:  Creating archives with cpio](https://youtu.be/rNWhXBSncsI?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[tutorialLinux: Basic tar Commands](https://youtu.be/tSRlNwaUgPQ?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[Backups : tar, gzip](https://linux.die.net/sag/backups-intro.html)

[Fundamental Backup Techniques:  tar, gzip, bzip2, rsync](https://linux.die.net/Intro-Linux/chap_09.html)

[Steven Gordon - Directory Operations: pwd, cd, ls, mkdir, rmdir, TAB autocomplete](https://youtu.be/sHGoJsAEpsM)

[Joe Collins: The "Disk Destroyer" - How to Use the dd Command](https://www.youtube.com/watch?v=BisJBC93sjQ)

[Unix Commands Tutorial for Beginners: System, File Systems, File Content, Handling, Archiving and File Transfer](https://youtu.be/hbzRWQjA6kI)

[Creating and Deleting Files and Folders in Linux](https://youtu.be/91FhiTyEaCU)

[Moving and Copying Files and Directories in Linux](https://youtu.be/GKEGNdNIQrw)

[Linux Leech: pwd](https://youtu.be/sqYUYHn-HKg)

[Linux Leech: cd](https://youtu.be/L8fD7KS9fGA)

[Linux Leech: ls](https://youtu.be/rWJrWWOpTkE)

[Linux Leech: mkdir](https://youtu.be/1v6bAz3Spg4)

[Linux Leech: rm and rmdir](https://youtu.be/BRkhwBexCuM)

[Linux Leech: cp](https://youtu.be/5YgIflLST4Q)

[Linux Leech: mv](https://youtu.be/Uox5X8O2Pdk)

[Linux Leech: less](https://youtu.be/ZQTt0LEoj3k)

[Linux Leech: file](https://youtu.be/E-SPhtL-jTM)

[Jason Wertz: Using Zip and Tar](https://youtu.be/SxlHniGiu90)

[Jason Wertz: Archiving Files in Linux](https://youtu.be/_CItUGbd3dw)

[UrbanPenguin: mkdir and rmdir](https://youtu.be/eDFhGyC0QUQ)

[UrbanPenguin: Copy and Move Files in Linux](https://youtu.be/E3hBL8GvOSQ)

[UrbanPenguin: Using the find command in Linux](https://youtu.be/cVT-a3v2WU4)

[UrbanPenguin: CentOS 7 Using gedit](https://youtu.be/z_v-0NqoRuc)

[Command Line Basics: Moving Around](https://youtu.be/bE9DyH43C2I)

[Command Line Basics: Copy, Move, Delete](https://youtu.be/0OJXXjD0qcg)

[Command Line Basics: Using Zip and Tar](https://youtu.be/SxlHniGiu90)

[Exercises in Backing up](https://linux.die.net/Intro-Linux/sect_09_06.html)

# 103.4 Use streams, pipes and redirects

Description: Candidates should be able to redirect streams and connect them in order to efficiently process textual data. Tasks include redirecting standard input, standard output and standard error, piping the output of one command to the input of another command, using the output of one command as arguments to another command and sending output to both stdout and a file.

Redirecting standard input, standard output and standard error
Pipe the output of one command to the input of another command
Use the output of one command as arguments to another command
Send output to both stdout and a file

Terms and Utilities:

    tee
    xargs

[IBM: Streams, pipes, and redirects](https://www.ibm.com/developerworks/library/l-lpic1-103-4/index.html)

[I/O redirection : using  > >> 2>&1 | grep](https://linux.die.net/Intro-Linux/chap_05.html)

[tutorialLinux: 'tee' - Watch & Log Command Output](https://youtu.be/09v8vDOpdYo?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[tutorialLinux: Shell Features - Pipes and Redirection](https://youtu.be/-Z5tCri-QlI)

[Jason Wertz: Intro to xargs](https://youtu.be/8kAB_VgokMY)

[UrbanPenguin: Using xargs in Linux](https://youtu.be/zcHGcIu_65k)

[UrbanPenguin: Redirecting and Piping in Linux](https://youtu.be/LF3RB7ln0os)

[Steven Gordon: Redirection and Pipes: grep, whoami, |, cut](https://youtu.be/Z7afaRSVJ6I)

[Unix Commands Tutorial for Beginners: Pipes & Redirects, Process Commands and File Attributes](https://youtu.be/fu_f0yiljj0)

[Exercises in I/O redirection and filtering](https://linux.die.net/Intro-Linux/sect_05_05.html)
 
# 103.5 Create, monitor and kill processes
Description: Candidates should be able to perform basic process management.

Key Knowledge Areas:
Run jobs in the foreground and background
Signal a program to continue running after logout
Monitor active processes
Select and sort processes for display
Send signals to processes

Terms and Utilities:

    &
    bg
    fg
    jobs
    kill
    nohup
    ps
    top
    free
    uptime
    pgrep
    pkill
    killall
    screen

[IBM: Create, monitor, and kill processes](https://www.ibm.com/developerworks/library/l-lpic1-103-5/index.html)

[UrbanPenguin: Screen](https://youtu.be/xf0ZuobQeCc?list=PLtGnc4I6s8dvO8uBaSn1udaBNhg0SO4W2)

[Processes inside out: process types, attributes, life and death etc](https://linux.die.net/Intro-Linux/sect_04_01.html)

[BeginLinuxGuru: Systemd Basics - Automatically restart crashed services](https://youtu.be/1UGSmPHU5dU)

[System Monitoring : top, iosta, ps, vmstat, lsof](https://linux.die.net/sag/system-monitoring.html)

[Managing processes: ](https://linux.die.net/Intro-Linux/sect_04_03.html)

[tutorialLinux: Processes Overview](https://youtu.be/ls5cGi12kGw)

[tutorialLinux: Process Signals](https://youtu.be/lP7xoqkqDZQ?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[tutorialLinux: State, Niceness, and How to Monitor Processes](https://youtu.be/vsEJz9aKGKU)

[tutorialLinux: The /proc Filesystem](https://youtu.be/0XdjODvsRN8)

[Jason Wertz: Managing Processes - performance, load, resources and killing processes](https://youtu.be/uVant1LicxI?list=PLHE8wkAai4cpXWVhQw4vU0GOQ98NUzrnC)

[Joe Collins: Linux Tip | How to use Htop](https://youtu.be/Qw2ZUf0hTF8?list=PLTXMX1FE5Hj5VXTRzXZlfpLSGuxgpn-OB)

[UrbanPenguin: Managing Linux processes with PS and KILL](https://youtu.be/a3zvlU6VWh8)

[UrbanPenguin: Managing foreground and background processes](https://youtu.be/93FljeF1He4)

[UrbanPenguin: Using top 1](https://youtu.be/fa7vSAjuFm8)

[UrbanPenguin: Using top 2](https://youtu.be/FDaG3e1opNg)

[UrbanPenguin: Using nohup to allows jobs to continue on logout](https://youtu.be/fEeFKU_9_S8)

[Steven Gordon - Processes: Ctrl-C {kill}, yes, Ctrl-Z {suspend} , jobs, fg, bg, ps, kill, top](https://youtu.be/AZeFiRK8YnM)

# 103.6 Modify process execution priorities
Description: Candidates should should be able to manage process execution priorities.

Key Knowledge Areas:
Know the default priority of a job that is created
Run a program with higher or lower priority than the default
Change the priority of a running process

Terms and Utilities:

    nice
    ps
    renice
    top

[IBM: Process execution priorities](https://www.ibm.com/developerworks/library/l-lpic1-103-6/index.html) 

[UrbanPenguin: Nice and Renice](https://youtu.be/QDijx6-eHyM)

[UrbanPenguin:  Using top in Linux](https://youtu.be/fa7vSAjuFm8)

# 103.7 Search text files using regular expressions
Description: Candidates should be able to manipulate files and text data using regular expressions. This objective includes creating simple regular expressions containing several notational elements. It also includes using regular expression tools to perform searches through a filesystem or file content.

Key Knowledge Areas:
Create simple regular expressions containing several notational elements
Use regular expression tools to perform searches through a filesystem or file content

Terms and Utilities:

    grep
    egrep
    fgrep
    sed
    regex(7)

[IBM: Search text files using regular expressions](https://www.ibm.com/developerworks/library/l-lpic1-103-7/index.html)

[UrbanPenguin: Search text files using regular expressions](https://youtu.be/RYuhAFLiHxE)

[UrbanPenguin: Learning SED Introduction to SED and cleaning config files](https://youtu.be/jN-zb5EM0cc)

[tutorialLinux: Filtering Output and Finding Things && , cut, sort, uniq, wc, grep](https://youtu.be/nLa6jAbULe8?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[Command Line Basics 8: Using the grep command](https://youtu.be/3w7xrQWRYrU)

[UNIX Shell Regular Expressions and the sed and grep commands](https://youtu.be/WX5Zfflvdt0)

[UrbanPenguin: Search text files using regular expressions](https://youtu.be/RYuhAFLiHxE)

[Steven Gordon - Redirection and Pipes: grep, whoami, |, cut](https://youtu.be/Z7afaRSVJ6I)

[Linux Leech: head](https://youtu.be/AB8FaKP-KnA)

[Linux Leech: pipes](https://youtu.be/9gSPo-9mLOs)

[Linux Leech: redirection](https://youtu.be/dXxBJ94D_0g)

[Linux Leech: sort](https://youtu.be/zxa94LLhLJI)

[Command Line Basics: Using the grep command](https://youtu.be/v7ZidbhkccU)

# 103.8 Perform basic file editing operations using vi

Description: Candidates should be able to edit text files using vi. This objective includes vi navigation, basic vi modes, inserting, editing, deleting, copying and finding text.

Key Knowledge Areas:
Navigate a document using vi
Use basic vi modes
Insert, edit, delete, copy and find text

Terms and Utilities:

    vi
    /, ?
    h,j,k,l
    i, o, a
    c, d, p, y, dd, yy
    ZZ, :w!, :q!, :e!

[IBM: File editing with vi](https://www.ibm.com/developerworks/library/l-lpic1-103-8/index.html)

[UrbanPenguin: Using vi The basics](https://youtu.be/HMpB28l1sLc)

[Text editors  - emacs and vi](https://linux.die.net/Intro-Linux/chap_06.html)

[Command Line Basics 9: Introduction to Vi/Vim editor](https://youtu.be/dyXK3d9Nxsw)

[Command Line Basics 10: Editing with Vi/Vim editor](https://youtu.be/KFxnHL5Th7c?list=PLVqGqrTs4ZWOhcApSWYIX_rnPMZDAClJa)

[Command Line Basics 11: More Editing with Vi/Vim editor](https://youtu.be/UlLnSa6UJ_Y)

[Free Code Camp: Vim isn’t that scary. Here are 5 free resources you can use to learn it](https://medium.freecodecamp.org/vim-isnt-that-scary-here-are-5-free-resources-you-can-use-to-learn-it-ab78f5726f8d)

[tutorialLinux: Text Editors - nano and vi - and commands](https://youtu.be/fEGSA68uAR4?list=PLtK75qxsQaMLZSo7KL-PmiRarU7hrpnwK)

[Opensource.com: Using vi-mode in your shell](https://opensource.com/article/17/3/fun-vi-mode-your-shell)

[Opensource.com: 7 reasons to love Vim](https://opensource.com/business/16/8/7-reasons-love-vim)

[Introduction to Vi/Vim editor](https://youtu.be/dyXK3d9Nxsw)

[Editing with Vi/Vim editor](https://youtu.be/KFxnHL5Th7c)

[More Editing with Vi/Vim editor](https://youtu.be/UlLnSa6UJ_Y)

------

[Linux Leech: dealing with spaces commands](https://youtu.be/lV3npHBt1xA)

[Linux Leech: wildcards](https://youtu.be/FqrYjWN0TZ0)

[Linux Leech: wildcard character classes](https://youtu.be/QrkH-xwh1fI)

[Linux Leech: Uniq utility](https://youtu.be/VRrd9ErU13w)

[Linux Leech: Permissions explained- symbolic permissions and chmod - part 1](https://youtu.be/OOhrUcm0Chc)

[Linux Leech: Permissions explained - part 2 directory permissions](https://youtu.be/481qUGt8pe4)

[Linux Leech: Permissions explained part 3 - octal and numerical permissions](https://youtu.be/nd2OJEFMdho)

[Linux Leech: Command substitution in Linux using backticks](https://youtu.be/VOOeXV4HYSA)

[Linux Leech: Nesting backticks Linux command substitution](https://youtu.be/T6C8sPB3pek)

[Linux Leech: Linux command substitution and nested substitution](https://youtu.be/hMGHqDz6fPc)

[Linux Leech: aliases in BASH](https://youtu.be/J8nGqkUJMxU)

[Linux Leech: save your BASH aliases](https://youtu.be/UBzFWyUF77s)

[Linux Leech: Redirect terminal output to another terminal](https://youtu.be/YU4pP3cKl7w)

-------

# Bash Basics

### The Basics of using Bash in Linux with a focus on Ubuntu

[Joe Collins: 8 part series](https://www.youtube.com/playlist?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[Access and Navigation](https://youtu.be/eH8Z9zeywq0?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[Creating & Editing Text Files](https://youtu.be/CaJYuRgRQxg?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[Privileges and Permissions](https://youtu.be/s23NqWKxOXk?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[Finding Documentation and Files](https://youtu.be/4r7V2-EBnR0)

[User Accounts and Passwords](https://youtu.be/XVCf0cou6EU?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[Managing Software](https://youtu.be/lNyJllHk2SA?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[System Administration Tools](https://youtu.be/4_21KZ3qKEI?list=PLTXMX1FE5Hj5ZJDt_WMbioFpdWO5SGy8r)

[Bash Scripting](https://youtu.be/57sp8Y0GL40)

----

### Brian Will: Unix terminals and shells 

  * [Part1](https://youtu.be/07Q9oqNLXB4?list=PLFAC320731F539902)

  * [Part2](https://youtu.be/hgFBRZmwpSM)

  * [Part3](https://youtu.be/GA2mIUQq48s)

  * [Part4](https://youtu.be/M82FUtqXdE8?list=PLFAC320731F539902)

  * [Part5](https://youtu.be/N8kT2XRNEAg?list=PLFAC320731F539902)

---

# 20 Linux commands every sysadmin should know

[Opensource](https://opensource.com/article/17/7/20-sysadmin-commands)

----

# Bash Exercises

* [Bash and Bash scripts](https://linux.die.net/Bash-Beginners-Guide/sect_01_07.html)

* [Writing and debugging scripts](https://linux.die.net/Bash-Beginners-Guide/sect_02_06.html)

* [The Bash environment](https://linux.die.net/Bash-Beginners-Guide/sect_03_08.html)

* [Regular expressions](https://linux.die.net/Bash-Beginners-Guide/sect_04_05.html)

* [The GNU sed stream editor](https://linux.die.net/Bash-Beginners-Guide/sect_05_05.html)

* [The GNU awk programming language](https://linux.die.net/Bash-Beginners-Guide/sect_06_05.html)

* [Conditional statements](https://linux.die.net/Bash-Beginners-Guide/sect_07_05.html)

* [Writing interactive scripts](https://linux.die.net/Bash-Beginners-Guide/sect_08_04.html)

* [Repetitive tasks](https://linux.die.net/Bash-Beginners-Guide/sect_09_09.html)

* [More on variables](https://linux.die.net/Bash-Beginners-Guide/sect_10_05.html)

* [Functions](https://linux.die.net/Bash-Beginners-Guide/sect_11_04.html)

* [Catching signals](https://linux.die.net/Bash-Beginners-Guide/sect_12_04.html