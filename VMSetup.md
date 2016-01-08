1- Virtual Box + Ubuntu server 15.10

2- hostname:chris1, username: chris, password: chris1234

3- software selection: openssh, dns, LAMP, Mail

4- mysql root user password: mysqlroot

5- postfix: no configuration

6- chris user passwordless sudo setup
```
 $> sudo visudo -f /etc/sudoers
 #includedir /etc/sudoers.d
 chris ALL=(ALL) NOPASSWD:ALL
```

7- chris tree setup
```
$> mkdir ~/data ~/users ~/log ~/tmp ~/lib ~/lib/pymodules ~/bin ~/src ~/run
$> chmod 777 ~/data ~/users ~/log ~/tmp ~/lib ~/lib/pymodules ~/bin ~/src ~/run
```

8- install nodejs, npm and bower
```
$> sudo apt-get install nodejs
$> sudo apt-get install nodejs-legacy
$> sudo apt-get install npm
$> sudo npm -g install bower
```

9- install git and prepare chrisreloaded repo
```
~> sudo apt-get install git
~> cd ~/src
~> git clone https://github.com/FNNDSC/chrisreloaded.git
~> cd chrisreloaded
~> bower install
~> ln -s ../../users users
```