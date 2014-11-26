# SSH Tunnel
I will assume you are using a GUI such as Sequel Pro (OS X), HeidiSQL (Windows), or MySQL Workbench (cross-platform). Here are the steps you will need to perform:

1. When setting up a new database connection, choose "SSH"
2. Your MySQL settings should be set to the following, unless you've customised your [Chassis configuration](https://github.com/Chassis/Chassis#configuration)
    * MySQL Host: "127.0.0.1"
    * Username: "wordpress" 
    * Password: "vagrantpassword"
    * Database: "wordpress"
    * Port: "3306"
3. Your SSH settings should look like the following:
    * SSH Host: 127.0.0.1
    * SSH User: "vagrant"
    * SSH Password: "vagrant"
    * SSH Port: 2222

![](https://cldup.com/39JA_hMZit.png)

(You can also use an SSH key to access MySQL instead; this should use `~/.vagrant.d/insecure_private_key` as the private key.)

This should be all you need to connect through an SSH Tunnel.

# phpMyAdmin

If you'd like to use [phpMyAdmin](http://www.phpmyadmin.net/home_page/index.php) perform these steps:

1. Download phpMyAdmin
2. Extract the zip to the root directory of your Chassis installation in a folder called `phpmyadmin`
3. Browse to [http://vagrant.local/phpmyadmin](http://vagrant.local/phpmyadmin)
4. Log in with the following, unless you've customised your [Chassis configuration](https://github.com/Chassis/Chassis#configuration)
    * Username: "wordpress" 
    * Password: "vagrantpassword"