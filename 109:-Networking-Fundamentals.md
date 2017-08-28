# 109.1 Fundamentals of internet protocols

Description: Candidates should demonstrate a proper understanding of TCP/IP network fundamentals.

Key Knowledge Areas:

Demonstrate an understanding of network masks and CIDR notation
Knowledge of the differences between private and public “dotted quad” IP addresses
Knowledge about common TCP and UDP ports and services (20, 21, 22, 23, 25, 53, 80, 110, 123, 139, 143, 161, 162, 389, 443, 465, 514, 636, 993, 995)
Knowledge about the differences and major features of UDP, TCP and ICMP
Knowledge of the major differences between IPv4 and IPv6
Knowledge of the basic features of IPv6

Terms and Utilities:

    /etc/services
    IPv4, IPv6
    Subnetting
    TCP, UDP, ICMP

[Opensource.com: An introduction to Linux network routing](https://opensource.com/business/16/8/introduction-linux-network-routing)

[Steven Gordon: Links vs networks; layering, OSI 7 layer model, TCP/IP 5 layer model](https://youtu.be/s3VOMCaU43A)

[Steven Gordon: Internetworking, routers and hosts, the Internet Protocol](https://youtu.be/oKYNR0bKypg)

[Steven Gordon: IP Addressing](https://youtu.be/OSbspmsKWs0)

[Steven Gordon: Special IP addresses](https://youtu.be/lA0XC0NY0NI)
 
# 109.2 Basic network configuration

Description: Candidates should be able to view, change and verify configuration settings on client hosts.

Key Knowledge Areas:

Manually and automatically configure network interfaces
Basic TCP/IP host configuration
Setting a default route

Terms and Utilities:

    /etc/hostname
    /etc/hosts
    /etc/nsswitch.conf
    ifconfig
    ifup
    ifdown
    ip
    route
    ping

 
# 109.3 Basic network troubleshooting

Description: Candidates should be able to troubleshoot networking issues on client hosts.

Key Knowledge Areas:

    Manually and automatically configure network interfaces and routing tables to include adding, starting, stopping, restarting, deleting or reconfiguring network interfaces
    Change, view, or configure the routing table and correct an improperly set default route manually
    Debug problems associated with the network configuration

Terms and Utilities:

    ifconfig
    ip
    ifup
    ifdown
    route
    host
    hostname
    dig
    netstat
    ping
    ping6
    traceroute
    traceroute6
    tracepath
    tracepath6
    netcat

[Linux Command Review: ifconfig, ethtool, arp, netstat](https://youtu.be/511onkvdmUg)

[Steven Gordon: Capturing Ping in a Virtual Linux Network](https://youtu.be/x_h_sFQqk5U)

[Steven Gordon: Netcat and TCP in a Virtual Linux Network](https://youtu.be/yDBk39ZGPdw)

[Steven Gordon: ifconfig, ethtool, netstat](https://youtu.be/WRqujFsR3Js)

[Steven Gordon: Address Resolution Protocol -arp](https://youtu.be/pxHWSczwHgE)

[Steven Gordon: netstat, /etc/services, /etc/protocols](https://youtu.be/9ird7Zcw1ZY) 

[Steven Gordon: netcat, nc](https://youtu.be/MLlzs6X2Pxw)

[Steven Gordon: Routing table, netstat -r, route](https://youtu.be/uHcGRF8M87M)

[Packet Capture: tcpdump](https://youtu.be/AfKSq2jZoDw)

[Packet Capture: Wireshark (2 of 3)](https://youtu.be/_HJkTpk8PpA)

[Packet Capture: Packet and Message Sequence](https://youtu.be/iBOT_aVjc9k)
 
# 109.4 Configure client side DNS


Description: Candidates should be able to configure DNS on a client host.

Key Knowledge Areas:

Query remote DNS servers
Configure local name resolution and use remote DNS servers
Modify the order in which name resolution is done

Terms and Utilities:

    /etc/hosts
    /etc/resolv.conf
    /etc/nsswitch.conf
    host
    dig
    getent
