Allowing remote access to a known user account like Administrator, root or admin for OpnSense is a terrible idea.  It allows an attacker to conduct an exhaustive attack using dictionaries of passwords against these known user accounts.  A security best practice is to disable Remote access as root.

***

Before disabling Remote access as root, create a administrator user. Otherwise, you will not be able to log in remotely after disabling root access.

In order to disable Remote access as root, the following steps must be performed.

1. Use the command `sudo vi /etc/ssh/sshd_config` to edit the config file for ssh.

2. Find the line `#PermitRootLigin yes` and change it to `PermitRootLogin no`. Make sure to remove the #.

3. Use the command `sudo systemctl restart sshd.service` to restart the ssh service.

This will disable access to any accounts with a uid under 1000, which are all predefined accounts in Linux. You will only be able to log in remotely through ssh via any accounts you have created.