## Vagrant Share

Vagrant 1.6 introduced [Vagrant Cloud](https://www.vagrantup.com/blog/vagrant-1-5-and-vagrant-cloud.html) which enables people with a free [Vagrant Cloud account](https://vagrantcloud.com/account/new) the ability to allow access to their local Vagrant install through the cloud via a URL. This is even better than only being able to access a Vagrant install via an IP address as anyone, anywhere can access your Vagrant installation using the temporary URL.

### Using Vagrant Share with Chassis

Chassis works wonderfully with Vagrant Share, however you need to reprovision vagrant so that Nginx will resolve the temp URL that Vagrant Share generates. Here's how to get up an running with Vagrant Share so that you can browse your Chassis install from any device or computer.

1. Run `$ vagrant up` if your Chassis install isn't already up and running.
2. Run `$ vagrant share`. If you haven't used `vagrant share` you'll see an notice like this:
![](https://cldup.com/VrBH0k_Oqm.png)
3. Once you've logged in run `vagrant share` again and you'll get a randomly generated URL. e.g.
![](https://cldup.com/tGVS3OAoKU.png)
4. Leave that running in your terminal. If you're logged into the Vagrant Cloud site you can see your box sitting in the cloud:
![](https://cldup.com/Z8MF1k7D1I.png)
5. You will now need to either create a `config.local.yaml` file inside your `content` directory or edit your `config.local.yaml` file to include the URL Vagrant Share generated. For this example I'll assume you haven't got a `config.local.yaml` file and you're creating one. For this example my `config.local.yaml` file would contain the following:
```YAML
hosts:
    - vagrant.local
    - rapid-ocelot-0705.vagrantshare.com
```
6. Open a new tab in your terminal and type `vagrant provision`. You should see puppet run and do something similar to this:
![](https://cldup.com/U6lBqggTWP.png)
7. You should now be able to enter the URL Vagrant Cloud generated on any device and access your Chassis install. e.g.
![](https://cldup.com/XYzIjhgWIJ.png)
8. Once you've done with Vagrant Share type `Ctrl + C` in the terminal window where Vagrant Share is running, delete your the URL in your `config.local.yaml` file and run `vagrant provision` again.