### Setup localization options ( en_US.UTF-8)
`raspi-config`

### Create new account - e.g.: mypi
`sudo adduser mypi`

### Add the new user to the same groups as the "pi" user
`sudo usermod newuser_name -a -G pi,adm,dialout,cdrom,sudo,audio,video,plugdev,games,users,input,netdev,spi,i2c,gpio` 

or edit the `/etc/group` file

### Lock the old "pi" user by removing the password
`sudo passwd -d pi`

### Install Apache 2 and SQLite
`sudo apt-get install apache2 sqlite`

`sudo service apache2 restart`

### Install PHP
`sudo apt-get install php php-gd php-sqlite3 php-curl libapache2-mod-php`

### Applications suggested for the use with ownCloud
`sudo apt-get install smbclient`

### PHP extensions needed to use ownCloud
`sudo apt-get install php-mysql php-mbstring php-gettext php-intl php-redis php-imagick php-igbinary php-gmp php-curl php-gd php-zip php-imap php-ldap php-bz2 php-phpseclib php-xml`

### Register owncloud trusted key
`wget -nv https://download.owncloud.org/download/repositories/production/Debian_9.0/Release.key -O Release.key`
then add it to APT `sudo apt-key add - < Release.key`

### Add the official OwnCloud package repository to Raspbian
`echo 'deb http://download.owncloud.org/download/repositories/production/Debian_9.0/ /' > /etc/apt/sources.list.d/owncloud.list`

update apt-get
` sudo apt update`

### Enable the Apache mod_rewrite module
For ownCloud to work correctly, we need the module mod_rewrite
`sudo a2enmod rewrite`

### MariaDb
`sudo apt install mariadb-server mariadb-client `

### Configure the Database
login to the MariaDB console as the root user
`sudo mysql -u root -p`

 create a new database owncloud
`create database owncloud;`

Create the user for owncloud
`CREATE USER IF NOT EXISTS 'owncloud'@'localhost' IDENTIFIED BY 'YOUR_PASS';`

grant all privileges to the owncloud database to the user owncloud
`GRANT ALL PRIVILEGES ON owncloud.* TO 'owncloud'@'localhost';`

and exit
`exit`

### Install ownCloud
`sudo apt install owncloud-files` 

### Configure Apache
edit the Apache default site configuration file /etc/apache2/sites-enabled/000-default.conf
change `DocumentRoot /var/www/html` to `DocumentRoot /var/www/owncloud` 

Then restart apache
`sudo systemctl restart apache2`

### Add data disk to fstab
In my case the following line is added:
`PARTUUID=0002ac7a-01  /media/data     ext4    defaults,noatime  0       2`

To find the PARTUUID of the partition write:
`sudo blkid`


### Create data directory for owncloud
In my case `mkdir /media/data/owncloud`

Change owner and group to www-data
`sudo chown www-data:www-data -R /media/data/owncloud`

### Ready 
to access and configure ownCloud through the WebUI --> enter the IP into the web browser



## Optional steps

### Avoid Automatic Upgrades
If you are installing ownCloud using one of the various Linux package managers, we strongly recommend that you avoid automatically updating the owncloud-files package, when running a system update or upgrade and when upgrading other packages. That way, there are no surprise changes (whether positive or negative) to your ownCloud installation.

If you are using APT, use apt-mark hold to mark the owncloud-files package as held. Here’s an example of how to do so:
`apt-mark hold owncloud-files`

To see if owncloud-files has already been held, use the showhold command, as in the following example. If it’s printed out to the console, then it’s being held.

`apt-mark showhold owncloud-files`

To unset owncloud-files as held back, use the unhold command, as in the example below.

`apt-mark unhold owncloud-files`

### Add owncloud/cron.php to cron
`crontab -u www-data -e

and add the line: 
`*/15  *  *  *  * php -f /var/www/owncloud/cron.php`

## Enable HTTPS support
If owncloud will be accessed from the outside world (i.e. WAN) HTTPS needs to be enable.

### Generate self-signed certificate:
`openssl req -new -newkey rsa:4096 -x509 -sha256 -days 1000 -nodes -out MyCertificate.crt -keyout MyKey.key```

### Enabling SSL Support
`sudo a2enmod ssl` and then `a2ensite default-ssl`

### Edit SSL configuration 
`sudo nano /etc/apache2/sites-available/default-ssl.conf`

Set the path to owncloud: 
`DocumentRoot /var/www/owncloud`

Set the path to certificate and key files:
`/home/potty/certs/cert.crt`
`/home/potty/certs/keyfile.key`

### Set trusted domain for owncloud
edit the:
`/var/www/owncloud/config/config.php`

and modify so that:
` 'trusted_domains' =>`
  `array (`
    `0 => '192.168.0.193',`
    `1 => 'borkomir.no-ip.org',`
  `),`

### Port forwarding 
In your router enable port forwarding so that the port 443 is forwarded to the raspberry pi


## Memory caching - will use Redis
### Install 
`apt install redis-server php-redis`
### configure
in
`sudo nano /var/www/owncloud/config/config.php`
add the following:

`'memcache.locking' => '\OC\Memcache\Redis',`

  `'memcache.local' => '\OC\Memcache\Redis',`

  `'filelocking.enabled' => 'true',`

  `'redis' => array (`

     `'host' => 'localhost',`

     `'port' => 0,`

  `),`




## Enable fail2ban
ToDo