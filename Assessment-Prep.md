When setting up a new environment, it is important to first understand what the goals of the environment are. In this case, a firewall, workstation, AD server, and DHCP server all need to be set up and connected on a domain.

The first thing I am going to do is "cable" everything in the environment. In vSphere, that would mean connecting my firewall server to my WAN and LAN, and connecting all other computers in the network to the LAN.

The first computer to set up is the firewall server. It is important to set this up and make sure it is working properly, since this is what effectively connects the computers on the network to each other and the Internet.

To do this, I will set the interfaces in the firewall server as well as configuring my workstation's IP manually to use the firewall as its default gateway. Then, I can test connectivity between the firewall and workstation, as well as locations on the Internet (8.8.8.8 is an easy IP to remember, it is Google's DNS server).

Once that is set up, I will create my domain on my AD server. I will set up DNS on the server, and I will create the necessary accounts (my normal and adm account), and join them to the correct groups. Then, I will join the workstation to my domain and ensure that I can log into the workstation with a domain account. 

However, Active Directory can take a while to set up. So, while some of those setups are running, I can get started on setting up my DHCP server. With that, I will configure its network and allow SSH on the firewall. Many system administrators manage their Linux Servers remotely, and I will be doing the same. and install DHCP services onto the computer. Then, I will configure DHCP so that IPs in a certain range will be assigned, and I will also configure the lease time. I will start the DHCP services and enable startup at boot, and also enable firewall access for DHCP requests. Then, once that setup is complete I can switch my workstation to obtain its IP address automatically and ensure that DHCP is working properly.

Finally, I will create an Organizational Unit (OU) in my domain through my AD server and create group policies that enforce various options. Once all that is complete, barring any issues, my environment will be set up and in the state that it was before it was reset.  