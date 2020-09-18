# Lab 03 - Linux

The goal of this lab is to configure a centOS Linux workstation and integrate it into a network that contains both Linux and Windows.

***

## Basic Configuration of centOS

There are many preliminary things that should be done in terms of basic configuration of a centOS box in a network.

The first thing to do would be to connect the computer to your network. To do this, cable your computer to your LAN network.

Then, log into the root user. In here, you can use the command `nmtui` to enter a basic GUI to configure the network and hostname of the system. This prevents the need to manually change configuration files.

In this GUI, the important things to note are whether are configuring the computer to use DHCP to obtain an IP address, or manual configuration. In my case, this computer will be used as a DHCP server, so I manually configured the network. In this case, I made sure to set the IPv4 address (make sure to include the network mask, whether its /24 or another), the Default Gateway, and the DNS server. Then, changing the hostname and activating the connection are the last things to do in the GUI.

An important step in the setup of a Linux machine is to create a user that is an Administrator rather than just using the root user. This improves security and reliability, since sudo (Super User Do), or Administrator, privileges can be enabled only when necessary. The following commands will be useful for this:

`adduser <username>` This  will create the user. It will prompt for you to set the password.

`moduser -aG wheel <username>` The moduser command is what will allow you to modify any part of a user. The flag -aG is what is telling the system to add this user to a group. wheel is the name of the Administrator group on centOS. There are other groups as well that you can add users to.

Once the user setup is complete, log out of the root user by typing `exit` and log into your newly created user.

**When you need root privileges**, there are two ways of achieving that. The first option is to prepend `sudo` to any command. It will ask for the sudo password, and that command will be executed with root privileges. The next option is good if you are going to need to run many commands with root privileges. Typing the command `sudo i` will enter you into root mode. You can verify this by the command `whoami`, which should produce output of root. To exit this mode, use the command `exit`.