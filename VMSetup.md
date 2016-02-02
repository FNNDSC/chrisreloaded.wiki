1- Virtual Box + Ubuntu server 15.10
(network: bridged adapter)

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
$> sudo apt-get install git
$> cd ~/src
$> git clone https://github.com/FNNDSC/chrisreloaded.git
$> cd chrisreloaded
$> bower install
$> ln -s ../../users users
$> cd plugins
$> mv */ tmp/
```

10- configure database
```
$> sudo apt-get install phpmyadmin
select apache
configure db for phpadmin with dbconfig-common - yes
mysql application password for phpmyadmin - chrisdatabasephpmyadmin
password of the database's administrative user - <leave blank << BAD
mysql database name for phpmyadmin - phpmyadmin
mysql username for phpmyadmin - phpmyadmin
name of the database administrative user - root
password of the database administrative user - mysqlroot
$> sudo chmod g+r /var/lib/phpmyadmin/blowfish_secret.inc.php
$> sudo chmod g+r /var/lib/phpmyadmin/config.inc.php
$> sudo vim /etc/phpmyadmin/apache.conf
alias at the beginning of the file - Alias /db /usr/share/phpmyadmin
$> sudo vim /etc/mysql/mysql.conf
add at the end of the file -
[mysqld]
bind-address = 10.12.12.12 #update with the ip
$> mysqladmin -u root -p create chris
$> mysql -u root -p chris < ~/src/chrisreloaded/doc/chris.sql
$> mysql -u root -p -e "GRANT ALL PRIVILEGES ON chris.* TO chris@localhost IDENTIFIED BY 'chris'"
$> mysql -u root -p -e "GRANT ALL PRIVILEGES ON chris.* TO chris@'%'IDENTIFIED BY 'chris'"

#chris user password: chris (identified by)
>> SHUTDOWN AND RESTART VM
```

11- configure apache2
```
$> sudo mv /var/www /var/www.orig
$> sudo ln -s ~/src/chrisreloaded/ /var/www
$> sudo chown -R chris /var/log/apache2
$> sudo chown -R chris /var/run/apache2
$> sudo chown -R /var/lock/apache2
$> sudo vim /etc/apache2/envvars
APACHE_RUN_USER=chris
APACHE_RUN_GROUP=chris
$> sudo vim /etc/apache2/sites-available/000-default.conf
...
  # START OF CHRIS MODIFICATIONS
  # DocumentRoot /var/www/html
  DocumentRoot /var/www
  <Directory />
    Options FollowSymLinks
    AllowOverride None
  </Directory>
  <Directory /var/www/>
    Options Indexes FollowSymLinks MultiViews
    AllowOverride None
    Order allow,deny
    allow from all
  </Directory>
  # END OF CHRIS MODIFICATIONS

...
$> sudo service apache2 restart
```

12 - allow drag and drop
```
$> sudo vim /etc/php5/apache2/php.ini
  ...
    upload_max_filesize = 100M = 104857600 Bytes
  ...
    post_max_size = 120M
  ...
$> sudo service apache2 restart
```

13 - DICOM listener
```
$> sudo apt-get install xinetd dcmtk python-numpy python-scipy python-matplotlib
$> sudo vim /etc/xinetd.d/chrislistener
service chrislistener
{
   socket_type         = stream
   wait                = no
   user                = chris
   group               = chris
   log_on_success      = HOST DURATION
   log_on_failure      = HOST
   server              = /home/chris/src/chrisreloaded/controller/pacs.listener.php
   disable             = no
   port                = 10501
}
$> sudo vim /etc/services
 ...
 # Local services
 # chris listener
 chrislistener      10501/tcp   # DICOM - CHRIS listener
 chrislistener      10501/udp   # DICOM - CHRIS listener
$> nc localhost 10501
#(should hang if everything is fine)
!!! NOT WORKING BECAUSE CONFIG.INC in CHRIS NOT UPDATED
```

# create local user
# create cluster user
# create cluster VM