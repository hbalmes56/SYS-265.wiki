# Setting Up Monica with Docker

### Monica is super helpful when 
## Installing Monica 
 - I needed to modify the same docker-compose.yaml file that i had my original wordpress running on... since I no longer needed it
 - To do this, I deleted the information in the file and added this (which I found online): 

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/0b7f9d93-318a-4596-8ecf-7e1c915f265e)
 - I ended up changing: username=monica and password=password
 - from there, go ahead and type in docker-compose up -d
 - I made sure to ufw allow ports 8080 and 80 so I could access the page as well from my wks01

## The Monica Dashboard
