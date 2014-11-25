# SSH Tunnel
I will assume you are using a GUI such as Sequel Pro (OS X), HeidiSQL (Windows), or MySQL Workbench (cross-platform). Here are the steps you will need to perform:

1. When setting up a new database connection, choose "SSH"
2. For MySQL Host enter "127.0.0.1"
3. Username: "wordpress" unless you've customised your [Chassis configuration](https://github.com/Chassis/Chassis#configuration)
4. Password: "vagrantpassword"
5. Database: "wordpress"
6. Port: "3306"
7. SSH Host: 127.0.0.1
8. SSH User: "vagrant"
9. SSH Password: "vagrant"
10. SSH Port: 2222

![](https://cldup.com/39JA_hMZit.png)

This should be all you need to connect through an SSH Tunnel.

# phpMyAdmin

If you'd like to use [phpMyAdmin](http://www.phpmyadmin.net/home_page/index.php) perform these steps:

1. Download phpMyAdmin
2. Extract the zip to the root directory of your Chassis installation in a folder called `phpmyadmin`
3. Browse to [http://vagrant.local/phpmyadmin](http://vagrant.local/phpmyadmin)
4. Username: "wordpress" unless you've customised your [Chassis configuration](https://github.com/Chassis/Chassis#configuration)
5. Password: "vagrantpassword"