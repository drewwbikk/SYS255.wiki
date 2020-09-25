# Lab 04 - DHCP

## Overview

**Dynamic Host Configuration Protocol (DHCP)** is a network management protocol that is used to automate the process of configuring devices on IP networks. A DHCP server dynamically assigns an IP address and other network configuration parameters to each device on a network so these devices can communicate with the rest of the network. 

DHCP uses **UDP** Ports 67 for the server and 68 for the client. DHCP uses UDP because it features its own session management features in its protocol, and therefore does not need the session management of TCP slowing down the communication.

### DCHP and Leases

DHCP assigns IP addresses to devices through **leases**. DHCP leases are just like leasing an apartment or car, the lessor (DHCP server) provides a lease of an IP address to the lessee (client). The lease of this IP address is only valid for a certain amount of time set by the DHCP server, but can be **renewed** if use of the IP address is needed for longer. However, the DHCP server or client can **release** the IP address and cancel the remaining time of the lease. This puts that IP address back into the **pool** of IP addresses the DHCP server can assign to a client when requested. If a client or DHCP server releases an IP address, the lease process must be started over again by the client for it to obtain a new IP address.

## How DHCP Clients and Servers Interact

### Typical Interactions

There are many different types of packets used by DHCP. Foremost, a **DHCPDiscover** message is sent by the client. A client will broadcast this packet to the network to search for a DHCP server. Then, the DHCP server on the network will respond with a **DHCPOffer** message, which offers the client an IPv4 address **lease**. The client will accept the offer by broadcasting a **DHCPRequest** message. Once the DHCP server receives this, it will send the client a **DHCPAcknowledgment** message accepting the request.

There are a few other types of DHCP packets that are not included in the common exchange between a client and DHCP server. The first of these packets is a **DHCPRelease** message. This is where the client sends a message to the server to release or cancel the lease for its IPv4 address. Once this is done, the client will no longer have an IP address on the network and will need to obtain a new lease for an IP through the DHCP server. 

### Other Interactions

There is also a **DHCPInform** packet. This packet is used by clients to obtain DHCP options from the server. This message can be used when a client has obtained an IP address through some other means, like manual configuration, and needs to obtain other local configuration parameters, such as the domain name and Domain Name Servers.

There are two sorts of DHCP errors. The first is a **DHCPNak** (negative acknowledgement) message. This packet is sent by the DHCP server when the IP requested by the client cannot be used. There are many cases where this could happen, like if that IP address is being used by another device on the network. After this message is received, the client must begin the lease process all over again.

The other DHCP error is the **DHCPDecline** message. This packet is sent by the client if it determines that the TCP/IP configuration parameters are invalid. Similarly to the DHCPNak message, once this message is sent, the client must start the lease process over again.
