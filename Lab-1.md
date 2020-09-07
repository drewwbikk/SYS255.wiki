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

WAN vs LAN:

Hostnames: 