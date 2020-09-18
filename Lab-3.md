# Lab 03 - Linux

The goal of this lab is to configure a centOS Linux workstation and integrate it into a network that contains both Linux and Windows.

***

## Basic Configuration of centOS

There are many preliminary things that should be done in terms of basic configuration of a centOS box in a network.

The first thing to do would be to connect the computer to your network. To do this, cable your computer to your LAN network.

Then, log into the root user. In here, you can use the command `nmtui` to enter a basic GUI to configure the network and hostname of the system. This prevents the need to manually change configuration files.

In this GUI, the important things to note are whether are configuring the computer to use DHCP to obtain an IP address, or manual configuration. In my case, this computer will be used as a DHCP server, so I manually configured the network. In this case, I made sure to set the IPv4 address (make sure to include the network mask, whether its /24 or another), the Default Gateway, and the DNS server. Then, changing the hostname and activating the connection are the last things to do in the GUI.

To ensure network connectivity, ping some spots on your network, like another workstation, your DNS server, or even your domain. Also, make sure to ping a site like google.com to ensure connectivity to the Internet.

***

An important step in the setup of a Linux machine is to create a user that is an Administrator rather than just using the root user. This improves security and reliability, since sudo (Super User Do), or Administrator, privileges can be enabled only when necessary. The following commands will be useful for this:

`adduser <username>` This  will create the user. It will prompt for you to set the password.

`moduser -aG wheel <username>` The moduser command is what will allow you to modify any part of a user. The flag -aG is what is telling the system to add this user to a group. wheel is the name of the Administrator group on centOS. There are other groups as well that you can add users to.

Once the user setup is complete, log out of the root user by typing `exit` and log into your newly created user.

**When you need root privileges**, there are two ways of achieving that. The first option is to prepend `sudo` to any command. It will ask for the sudo password, and that command will be executed with root privileges. The next option is good if you are going to need to run many commands with root privileges. Typing the command `sudo i` will enter you into root mode. You can verify this by the command `whoami`, which should produce output of root. To exit this mode, use the command `exit`.

***

**Make sure to add DNS entries in your AD (Active Directory) for your new computer to ensure other devices connected to the network can reach it by hostname.** Don't forget to also add a PTR record.

***

## Remote Access to your new Server

It is common for System Administrators to manage Linux servers remotely via SSH. Windows 10 now has an SSH client built in, so it is simple to get going with this.

The command for this is `ssh <username>@<hostname>`. It will ask you to provide the password for that machine, and then you can manage your Linux server remotely.

***

## Bash History

One of the features of Linux is that it logs the command history, or bash history, of the machine. There are both benefits and drawbacks to this. For example, bash history can be useful in monitoring usage of the server, and ensuring that users accessing the machine are doing only what they are required to do. However, it poses a security threat. In the bash history, sensitive information such as usernames and passwords are stored in plain text. If an attacker was trying to compromise your network, they could theoretically obtain privileged credentials through the bash history file.

Therefore, it is important to know how to delete the bash history. Whether you want to delete a specific line, or the contents of the entire file, first, you will want to view the history. To do this, use the `history` command. This can be coupled with the `head` or `tail` command to view the beginning or end of the history. For example, if you wanted to view the last ten entries of the bash history, this is the command you would use:

`history | tail -n 10` In this example, a **pipe** is used. A pipe passes the output of the first command as input of the next. In this example, it is taking the output of the `history` command, and passing it to the `tail` command to only show the 10 most recent entries.

The bash history lives in the root directory, and is named `.bash_history`. To delete the contents of the .bash_history file, use the following command:

`cat /dev/null > ~/.bash_history` This command will delete the contents of the .bash_history file while keeping the file in place. In other words, **this does not delete the file, only the contents.**

Breaking this command down: cat is the concatenate command. It can create and combine files in Linux, and is very common. /dev/null is a file that reads `null`. This command is then sending the output `null` to .bash_history, effectively emptying the contents of the file, or in other terms, clearing the history. 