## Install the DHCP Role and Remote Management Feature

To install DHCP on the remote Windows Server, click "Manage" -> "Add Roles and Features"

Select the remote server (fs01-andrew).

Select "DHCP Server"

Finish the installation and authorize DHCP on the local domain using a Domain Administrator's account.

Then, to install DHCP remote management, click "Manage" -> "Add Roles and Features"

Select the primary server (ad02-andrew).

Select "Remote Management Tools" -> "DHCP"

Finish the installation.

## Configuring the DHCP Server