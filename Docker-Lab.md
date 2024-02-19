# Here are all the steps I took to complete this Lab:

##  First I needed to Configure my new Docker VM...
 - I went into 00-installer-config.yaml and added the specific information necessary to do so. 
 - I needed to add my IP address (and subnet mask), the routes and the nameservers, and change dhcp to false. 
 - This would allow me to join the domain and also ensure correct static IP creation. 
 - From there I configured my new hostname: docker01-hadley
 - I used nano /etc/hostname to change it to my desired name
 - I also ran the command hostnamectl set-hostname docker01-hadley
 - And finally for hostname things I nano-ed into /etc/cloud/cloud.cfg and made sure preserve_hostname was set to true
 - I then needed to disable root ssh (which we do on most of our machines) so I nano-ed into /etc/ssh/sshd_config and changed PermitRootLogin to No
 - I needed to add a named sudo user after this, by which I did sudo adduser hadley (which it asked for password and other credentials)
 - Then I typed sudo visudo and added myself under root, to grant me sudo perms as well.
 - I then went onto my mgmt01 device and made sure to add my docker VM to the proper zones, which allowed me to ssh into it (and get my first deliverable done)

## Installing Docker:

 - Installing Docker was very easy, and I followed the steps provided on this site: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 
 - After this installation I was able to get the next deliverables (2-4)

## Installing Docker-Compose:
 - Docker-compose was another easy to follow installation, using and completing step one from this link: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04 
 - Doing this allowed me to finish up deliverables 5-8

## Browsing Session With Docker:
 - By typing in http://docker01-hadley:32768 into my browser bar, I was greeted with "Hello world!"
 - My docker was successful in a web session

## Wordpress:
 - Wordpress was not too difficult to install, and I followed the instructions on this site: https://github.com/docker/awesome-compose/tree/master/wordpress-mysql 
 - Unfortunately during this, I hit a roadblock, and my wordpress was giving me an error. 
 - I tried the good old fashioned method of systemctl reboot, and huzzah! it worked and loaded up
 - From there I was able to put http://docker01-hadley:80 into the browser bar, and it returned my newly modified and super sweet wordpress page. 

-----------------------------------------------------------------------------------------------------------------

# Some Useful Commands with Docker:

docker-compose up -d

docker run

docker ps

docker run -d -P training/webapp/python app.py

systemctl (commands as a whole)

docker compose ps

docker images
