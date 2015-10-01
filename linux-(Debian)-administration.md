* ### Accessing your router configuration website remotely throught the SSH  

 * connect to your linux server using the followin SSH command  
   `ssh -p {the_SSH_port_you_are_using} {ip_address_of_your_server} -L 8888:192.168.0.1:80`  
   where the '192.168.0.1' is the ip address of your router within your local network.
 * Now open your web browser on your client and enter  
  `http://localhost:8888/`  
  this will open your router configuration site  

* ### Accessing your linux server using Remmina through SSH connection  
 * [on Client] - install Remmina 
 * [on Server] - install vnc4server and start it by writing `vnc4server`
 * [on Client] - start Remmina and set the following options:  
    * Basic-->Server: localhost:5901  (assuming your DISPLAY number is 1)
    * SSH-->Enable SSH Tunel: (checked)  
    * SSH-->Custom: {i_paddress_of_your_server}:{SHH_port_number}  
    * SSH-->User name: {your_user_name}   
    * SSH-->Check the "Password" radiobutton
 * [on Client] - connect using Remmina   
  
* ### ssh -p {port_number} {user@ipaddress} -L 8888:localhost:5901  
ssh -p {port_number} {user@ipaddres} -R 6000:localhost:6000
 
* ### Using backports on debian 
 * add this line to your /etc/apt/source.list file:  
`deb http://http.debian.net/debian wheezy-backports main `  
 * Run `aptitude update`  
 * Run `aptitude -t wheezy-backports search "package"` to find the desired package  
 * Run `aptitude -t wheezy-backports install "package"` to install

* ### Beaglebone Black (debian) - Internet through USB
 * Preconditions: **eth0** is the main adapter; **eth1** is the USB adapter
 * On the PC write: `sudo iptables --table nat --append POSTROUTING --out‐interface eth0 ‐j MASQUERADE`
 * On the PC write: `sudo iptables --append FORWARD --in‐interface eth1 ‐j ACCEPT`
 * On the PC write: `sudo bash ‐c 'echo 1 > /proc/sys/net/ipv4/ip_forward'` 
 * On the BBB write: `/sbin/route add default gw 192.168.7.1`
 * On the BBB write(optional): `echo "nameserver 8.8.8.8" >> /etc/resolv.conf`
 * On the BBB (optional) add the following line `dns-nameservers 8.8.8.8`to the file `/etc/network/interfaces` 

* ###  Add Multiple WiFi Access Points 
 * In the file /etc/network/interfaces set the following:  
  >  allow-hotplug wlan0  
>    iface wlan0 inet manual  
>    wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf  
>    iface home inet dhcp  
>    iface gigaset inet dhcp  

  
 * In the file /etc/wpa_supplicant/wpa_supplicant.conf add the following:   

  >   ctrl_interface=/var/run/wpa_supplicant   
>    ctrl_interface_group=netdev  
>    ap_scan=1   
>    fast_reauth=1  
>    eapol_version=1  
>    
>    network={  
>         ssid="porkin-1"  
>         psk="Zombiblabla"  
>         id_str="home"  
>    }  
>      
>    network={  
>         ssid="Inteno-1111"   
>         psk="12345678"  
>         id_str="gigaset"  
>    }  
  
* ###  Send emails from the command line (using MTA)  
 * Install **ssmtp** (uninstall Exim4 if installed)   
  * Add the following to the /etc/ssmtp/ssmtp.conf:
> mailhub=smtp.gmail.com:587  
> hostname=PC-At_work  
> UseTLS=YES  
> UseSTARTTLS=YES  
> AuthUser=myemail@gmail.com  
> AuthPass=mypassword  

 * Install **mailutils**  
 * Send my by writing `mail  email_here@gigaset.com`
  
* ### Connect to Serial Com Port remotely through TCP
 * On the remote machine (windows) start server service `Pira CZ Remote COM Port`:
    * [www.pira.cz](www.pira.cz)
    * example: the service will listen on port 5555 and will have the ip addres 192.168.2.20
 * On the client machine (linux) use socat to connect to the server:
    * `sudo socat pty,link=$HOME/dev/vmodem0 tcp:192.168.2.20:5555`
    * after execution of the command a virtual COM port `vmodem0` will be created in directory `$HOME/dev/`