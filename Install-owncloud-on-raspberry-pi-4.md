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

### 