# Git & Linux SSH Script Lab

***
## Installing and Setting Up Git on Docker01

 - Installing git was easy and it was a simple sudo apt-get install git
 - after this I was able to clone my git repo with the code (https) link in the github itself
 - I needed to make sure to create a PAT (personal access token) which I have done in one of my other classes, so I used the one I already had.
 - It was annoying to type the code in each time lol
 - From there I was able to create directories and finish the first few deliverables.

***
## Installing and Setting Up Git on mgmt01

 - Git bash is my favorite and very easy to use, so I enjoyed this part of the lab.
 - I did the same commands as on docker01, such as git clone, and added my GitHub via PAT to set it up. 
 - From there I was able to complete more commits and pushes into my GitHub
 - I learned how to recommit by doing git commit --amend (which is a great new feature I will be using more often)

***
## Installing and Setting Up Git on web01

 - I needed to install git with sudo yum install git
 - I was able to crate new directories for a public key and some code
 - I generated the public and private key pair, and saved the public key into the public-keys directory.
 - Then I git commit and pushed to get it into my GitHub

***
## Git Pulling

 - Git pulling is essential when working with multiple different stations
 - by git pulling it ensures that your stuff is up to date

***
## SSH Script

 - by modifying the SSH script that I had I was able to ssh into docker01 without a password

***
### Issues
 - I didnt have too many issues with this lab, other than some silly mistakes
 - The only issue I had was at the end, and my script was not working the way it should have been unfortunately. 
 - I had found the script online and tried to make changes that might work but I ended up reverting to the original.
 - Other than that this lab was pretty good