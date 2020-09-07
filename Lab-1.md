# Lab 1 Tech Journal

This lab is the very first step in building a small enterprise network and will serve as the foundation of future labs.

* Configuring pfSense (command line)
    * In order to achieve network connectivity, the interfaces for WAN and LAN must be assigned (option 1).
    * Then, the interfaces' IP addresses must also be assigned. This will allow configuration from a GUI-based workstation on the web configuration page.
* Configuring the Network in Windows
    * The IPv4 config must be configured to establish a connection with the router, before DHCP is set up on the router.

# Traceroute

Traceroute is a very useful command in determining the path taken to get to an IP address from the workstation the command is entered on. At its most basic command statte `tracert <ip>` will display the path. There are many useful parameters that can be used as well. These are a couple of useful ones I found.

`/h <MaximumHops>` | Specifies the maximum number of hops in the path to search for the target (destination). The default is 30 hops.

`/w <timeout>` | Specifies the amount of time in milliseconds to wait for the echo Reply message corresponding to a given echo Request message to be received. If not received within the time-out, an asterisk (*) is displayed. The default time-out is 4000 (4 seconds).

* Source: https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/tracert 

# WAN vs LAN

* WAN (Wide Area Network) - A WAN's ownership can be private or public. Its speed is slower, due to more congestion and the larger size of the network compared to a LAN. WAN works on the principle of point to point.
* LAN (Local Area Network) - A LAN's ownership is private. Its speed is faster, due to generally less congestion and smaller size of the network compared to a WAN. LAN works on the principle of broadcasting.

* Source: https://www.geeksforgeeks.org/difference-between-lan-and-wan/

# Hostnames

A name is a label that is used to distinguish one thing from another. Computers have always needed unique addresses to talk to each other. The hostname began as a string of alphanumeric characters and has evolved to its current definition, where hostname means a Fully Qualified Domain Name (FQDN) that absolutely and uniquely identifies every computer connected to the Internet using the Domain Name Service (DNS) naming hierarchy. The true identifier a computer needs in order to communicate on a network is a network address. However, it is user friendly to associate a hostname with a computer, while the computer maintains its internal numerical network address.

* Source: https://whatismyipaddress.com/hostname