To install Apache, use the following command: 

`sudo yum install httpd`

This will install the httpd (or Apache) package on your linux server.

It is important to add the required ports/services to your firewall (don't forget to reload the firewall after):

`firewall-cmd --add-service=http --permanent`

`firewall-cmd --add-service=https --permanent`

To start httpd:

`systemctl enable httpd` This enables httpd to start on startup of system.
'systemctl start httpd` This starts the httpd service. 

