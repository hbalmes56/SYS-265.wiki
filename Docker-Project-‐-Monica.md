# Setting Up Monica with Docker

### Monica is super helpful when you want to keep track of your public relationships or other information on people around you. It can keep track of financial information, contact information, and you can write journals on your own personal tasks throughout the day. 
 
## Installing Monica 
 - I needed to modify the same docker-compose.yaml file that i had my original wordpress running on... since I no longer needed it
 - To do this, I deleted the information in the file and added this (which I found online): 

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/0b7f9d93-318a-4596-8ecf-7e1c915f265e)
 - I ended up changing: username=monica and password=password
 - from there, go ahead and type in docker-compose up -d
 - I made sure to ufw allow ports 8080 and 80 so I could access the page as well from my wks01

## The Monica Dashboard
 - Monicas dashboard is SUPER easy to navigate and has a lot of useful tabs!
 - First we need to log into Monica...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/41704cb2-32b3-4b51-9f4b-ac8c5d759db9)

 - Enter your login credentials, and by doing so you will be redirected to the main dashboard of Monica
 - On my dashboard, I added my mom and Joe Eastman as contacts, so they are at the top. Here is what it looks like... 

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/e8fe4948-e54d-4548-b5f2-6b2ad167d7dc)

 - There are lots of other features to check out, such as a list of contacts, a Journal option where you can write about your day or take notes on certain events that have happened, as well as settings!
 - Overall, Monica is great for keeping track of relationships and storing information on people either in a business setting or a familial one!


***
## Issues I Encountered

 - Monica was very straight forward to learn, and there are so many resources on the internet to help me with it.
 - I did have one issue where I had multiple Monica's running when I would type docker ps... So I had to stop those from operating and make sure that my information was correct.
 - I think from this mishap, my firewall was not working properly for some reason and my information was not displaying, so to solve this I simply created a new directory called TEST and copied my work into it.
 - This thankfully solved my problem and Monica was up and running after that!!


***

Here's a link to my video! It is a great rundown of everything and I went through to get this to work!

https://champlain.instructuremedia.com/embed/a16a65f9-f4dd-4406-ad51-1a4539af435e

