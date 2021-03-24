Each Linux system has their own local credentials (/etc/passwd and /etc/shadow), while Windows has both local accounts and centralized accounts in the form of active directory. The ability to easily join a Linux system to a Windows Active Directory Domain is a huge win for centralized account management and security.

## Joining a Linux Server to a Windows Active Directory Domain

Use the following command to install the packages needed: 

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Use the following command to join the linux server to the domain:

`realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL yourdomain.local`

Be sure to make the domain capital letters in order to help realm discover the domain correctly.

Use the following command to check if the domain join was a success. If it is, you will see your domain's details in the output:

`realm list`