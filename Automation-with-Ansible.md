# The Lab Itself

***
 - most of this lab was pretty straightforward, as it was working on the deliverables and following the steps to install Ansible..
 - I ran into a couple problems with Webmin and Chocolatey, which I will list below. 

## Installing Insible

***
 - First I needed to configure my ansible workstations, which was an easy task, involving nmtui and going into the /etc/netplan/*.yaml file.
 - I also needed to make named sudoed users... myself and another user called deployer on each station, amking sure each password matched each other.
 - After doing this my machines were ready to set up and install Ansible.
 - I used the command - sudo apt install ansible sshpass python3-paramiko
 - I also made sure I would be able to ssh into each of my workstations
 - to make sure my sudoed deployer user could ssh without a password... i needed to create this script...
![image](https://github.com/hbalmes56/SYS-265/assets/113155772/a15bbbfa-b69e-4015-ad36-8e18f942d3ff)

 - I created an RSA keypair by running a couple commands found in the lab explaination. 
 - from there I was able to ping an inventory.txt file that I had made in my ansible workstations.
 - I had a little trouble with this part because the passwordless thing was being finicky... but I was able to show that both were able to ping in the end. 
 
## Webmin

 - UNfortunately I had way too many issues with webmin, and I could not get it to run.
 - I tried to seek help from two different friends and one of them informed me that the galaxy page was not running and therefore it would not work properly because of it. 
 - I tried to work around this (with the help from another friend) but it didnt work and I kept getting the same issues each time.

## Chocolatey

 - I also had some issues with chocolatey...
 - Unfortunately when I went to run my playbook I was blessed with an error code saying that chocolatey was already installed. 
![image](https://github.com/hbalmes56/SYS-265/assets/113155772/edc27197-2d6c-465b-9411-d50b271c2d2d)

 - When I tried to uninstall and run the command again it gave me the same error code.
 - I dont know if I did the uninstallation process wrong or if it is something else.
 - Had I gotten the chocolatey to work I would have been able to successfully run my playbook...
![image](https://github.com/hbalmes56/SYS-265/assets/113155772/10f3216a-299f-41b7-964c-c43c06caf671)

 - I would have been able to see the installed packages had I been able to work around my chocolatey issue.

### Overview

 - Overall ansible is used heavily for automation and how to work on our own playbooks to fit our needs
 - I think it was definitely something essential to learn I just wish I could get the issues I had to work out in the end.