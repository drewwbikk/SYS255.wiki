To install Apache, use the following command: 

`sudo yum install httpd`

This will install the httpd (or Apache) package on your linux server.

It is important to add the required ports/services to your firewall (don't forget to reload the firewall after):

`firewall-cmd --add-service=http --permanent`

`firewall-cmd --add-service=https --permanent`

To start httpd:

`systemctl enable httpd` This enables httpd to start on startup of system.
'systemctl start httpd` This starts the httpd service. 
`systemctl restart httpd` This restarts the service. 

Visit your web server using a browser and you should see Apache's default welcome page. If you see this, the installation was completed successfully. Now, you'll want to remove the welcome page.

To remove the welcome page, edit the file `/etc/httpd/conf.d/welcome.conf` and comment out every line. This is better than deleting the file since it would be recreated when any Apache upgrades are installed.

The next thing to do is to install PHP. PHP is a scripting language that allows for dynamic data and rendering. To install php, use the following command:

`sudo yum install php` Make sure to restart apache after installing PHP.

Now, it's time to start creating webpages. To do this, browse to the directory where webpages are stored: `/var/www/html`. In here, create a new file called `index.php`. This will be the default file that will be loaded when visiting the web server. 