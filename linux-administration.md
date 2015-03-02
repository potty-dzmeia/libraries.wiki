* Accessing your router configuration website remotely throught the SSH
 * connect to your server using the followin SSH command  
   `ssh -p {the_SSH_port_you_are_using} {ip_address_of_your_server} -L 8888:192.168.0.1:80`  
   where the '192.168.0.1' is the ip address of your router within your local network.
 * Now open your web browser on your client and enter  
  `http://localhost:8888/`  
  this will open your router configuration site
