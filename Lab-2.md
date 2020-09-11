# Lab 2 Tech Journal

This lab configures a Windows Server 2019 virtual machine that provides domain name and active directory services for the 10.0.5.0/24 network.

***

# Active Directory

**Active Directory (AD)** is a directory service provided by Microsoft for networks using a Windows domain. A server running Active Directory Domain Service (AD DS) is called a **domain controller**. It authenticates and authorizes all users and computers in the domain--assigning and enforcing security policies for all computers in the domain. 

Setting up Active Directory can be a huge asset in enterprise networks. For example, my school, Champlain College, uses AD DS to centralize users and enforce security policies on all computers on our school network. It allows me to log into any computer on the domain using a single set of credentials, and it ensures that the experience is the same, no matter what workstation on the domain I have logged into. It is incredibly useful for user management, and inherently also permission management. When logging onto a domain using AD DC, access rights are defined, like whether the user is a normal user, domain admin, or part of any other predefined group. 

***

# DNS

**Domain Name Service (DNS)** is a hierarchical and decentralized naming system for computers, services, and other resources connected to a network. At a basic level, it translates domain names (like www.google.com) into its associated numerical host address, or IP address. 

***

When setting up AD DS and DNS, I have found the following commands useful in making sure things are going smoothly:

*  `nslookup` This command is incredibly useful for determining what DNS server a workstation or server is connected to. In order for AD DS to work properly, all computers on the domain must be using the AD Server as their DNS server. This is a great way to check that. Using this command against the firewall and domain itself can also ensure that DNS is all working properly, and that your Forward and Reverse Lookup Zones are configured properly.

* `ping` In the same regard as nslookup, this command is useful for ensuring connectivity in the domain. Pinging by IP and hostname can help troubleshoot/ensure that DNS and connectivity are both working properly. 

* `whoami` The whoami command is useful for ensuring that the workstation you are on is connected to the domain. It is extremely important that this is ensured before you are done setting up the workstation on the domain. Otherwise, the entire purpose of having AD DS on that workstation is not met. 

* `hostname` The hostname command is great for configuring Forward and Reverse Lookup Tables in DNS. It Can tell you your hostname, which makes it easy to configure the hostname field when setting up DNS. 

* `ipconfig` This is another great command that can help when configuring DNS. It will quickly tell you the computer's IP address, as well as its Default Gateway.