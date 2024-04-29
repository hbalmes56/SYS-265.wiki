(use the links on the side to easily navigate the information... or scroll... I guess)
![happy cat](https://github.com/hbalmes56/SYS-265/assets/113155772/1296e71f-797d-4ec6-b496-495f42a25dfc)

# FINAL PROJECT

 - You and your team are going to build a medium-sized enterprise from scratch for a client over a period of some weeks. 
 - Your team will demonstrate your integration efforts to a client’s manager as part of user acceptance testing in a series of two milestones and a Final Deliverable. 

***

## NETWORK DIAGRAM

[Network Diagram](https://github.com/hbalmes56/SYS-265/blob/main/FINAL%3A%20NETWORK%20DIAGRAM)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/40ca308b-9dd7-40e2-ae5f-8e2b4a31d4c5)

***

## RVTM

[RVTM](https://github.com/hbalmes56/SYS-265/wiki/Final-Project:-RVTM)

***

## MILESTONE 1

 - Provide a link to your group GitHub repo that shows:
 - Incorporates the following GitHub features: Wiki, Issues, Labels, Milestones, and Boards
 - Build documentation for each system involved
 - Build RVTM that is in progress for each system
 - Build Network Diagram with relevant details and design via https://www.planttext.com/
 - Example Network Diagram Here
 - IPs, Hostnames, OS's, Services (some servers might have 2+ services, so include them as well)

AND
 - Quick Video proving:
 - Routing works (system to system, system to internet)
 - WKS1 and WKS2 are AD Domain joined
 - ADDS is redundant
 - Reference Network Diagram
 - All Team Members present on their GitHub repo portions referencing their features listed above

***

### Configuring Our Firewall

 - Our firewall machine, FW, will be connected to both the WAN and the LAN
 - When powering on the firewall, you will be greeted by the pfSense welcome screen (shown in the image below). From here we can configure our firewall. 

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/afe792e5-7508-463c-85d9-f8838f3b1660)

***

 - First we are going to configure our WAN interface by pressing option 2. It should look like this...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/31adb4d0-1961-478e-bd5f-880544ff3e44)

 - We are going to do something similar with our LAN interface. It should look like this...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/f30cdb7a-a4fc-4f94-9f6f-e530e1a16d02)

 - Here's what the final result should look like:

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/39cffc01-c4f1-4d16-9eaf-89e5648af5a0)

***

### Configuring Our Firewall Pt. 2

 - To run pfSense, we first need to configure our W1 machine.
 - First we rename our PC to W1-squad (be sure to restart your pc after so changes take affect)
 - BY entering lusrmgs.msc into the search bar, we are then taken to Local Users and Groups settings
 - Here we can create a new user called squad-adm
 - Here is what the setting should look like before creating the user...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/a3c1e586-e890-49e6-b182-e0b18e28f834)

 - After squad-adm is created we will then right click the name and click on properties
 - Under the “Member Of” tab, we will add it to the Administrators Group.
 - Go ahead and restart the workstation once more so the changes take affect

***

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/94720d46-c02a-4b99-ae77-6021d496eba6)

***

 - We then set up our IP address for W1
 - Under control panel, go into Network and Internet, Network and Sharing Center, Ethernet0, then Properties. 
 - Double Click on Internet Protocol Version 4 (TCP/IPv4)
 - From here fill in the following information...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/f11a1ece-37bd-46a8-8051-ba92b6a5251b)

 - Feel free to restart the machine once more so the IP takes hold.

***

 - Now we can head over to our browser.
 - BY typing our default gateways IP adress into the browser bar, we are redirected to the pfSense homepage.
 - Follow the Images to configure pfSense properly... 

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/aca4318f-ec1d-4d5c-b834-6a57542ed88e)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/3a3fc556-e743-4190-a406-6688aeac69e4)

 - All the other options will be default configurations.
 - Repeat the same Windows User and IP configuration steps in the W2 machine

***
### Prepping DC Machines

 - Turn on and log into the DC workstations
 - by using the sconfig command, enter the information below...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/64f43706-0c31-4d55-8bf2-ff4afc735d77)

 - By entering these, they can be connected to the network and domain.

***

### Configuring ADDS

 - Log into workstation MGMT
 - Follow the same windows configuration steps for user and IP configuration
 - By going into Server Manager, we can add our DC1 and DC2 machines to our known servers list

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/7380da07-6502-4f36-a3b2-1a61900f8b53)

***

 - From here, stay in Server Manager and go into Server Roles, and select these options... 

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/9cba868f-11bd-4ecb-9478-a933e56acb90)

***

 - Configure AD and DNS around the 172.16.1 network by adding new A records for each machine and specifying their Hostnames/IP Addresses
 - Then add all machines that we have used so far to the DC1 and DC2 DNS
 - We also made note that the DC machines functioned redundantly and all IPv4 static configurations used both DNS servers as primary and alternatives, like so...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/bd8b420e-45ca-4c00-a94d-9f816071cfe7)

 - We finished up by adding all workstations to the domain
 - Windows stations use the sconfig command and editing the settings within the GUI... OR by clicking on This PC (in file explorer), Properties, Change PC WorkGroup or Domain

***

### Issues along the way for this Milestone

 - Windows not displaying the “Other User” option during sign in
 - Both Admin accounts for the local machine and domain were named Administrator, causing login issues
 - Was receiving Kerberos Authentication Errors from server manager when attempting to add DC-2 into my known server pool
 - Was receiving Access Denied Errors from server manager when attempting to add DC-2 into my known server pool

***
***

## MILESTONE 2

 - Provide a link to your team's GitHub repo that shows the build documentation for each system involved as well as the RVTM that is in progress for each system.
 - Provide a link to your group tech wiki that shows:
 - Incorporates the following GitHub features: Wiki, Issues, Labels, Milestones and Boards
 - Build documentation for each system involved
 - Update RVTM that is in progress for each system
 - Update Network Diagram with relevant details and design via https://www.planttext.com
 - Example Network Diagram Here
 - IPs, Hostnames, OS's, Services (some servers might have 2+ services, so include them as well)

AND
 - Quick Video proving:
 - Redundant Linux DHCP works
 - Ansible Controller and nodes are configured
 - Util is domain joined
 - MGMT02 configured
 - Reference Updated Network Diagram, different from Milestone 01
 - All Team Members present on their GitHub repo portions referencing their features listed above

***

### Configuring DHCP 1 & 2

 - Starting up for this part, we first powered on both DHCP machines
 - Run the command 'nmtui' to fill in the following networking information:

**DHCP1**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/14643928-ef8e-42a0-97d6-7a2ff7cf7c4a)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/0972e05a-6e06-4b2a-b0ac-651ecb44fa2e)

***

**DHCP2**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/892f7288-1686-4c73-b574-bfd6607a7bdf)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/6286f543-e9a0-49fb-bf16-ca11dec9f903)

***

 - Then from MGMT we added DHCP to AD DS (adding them to our domain)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/859cdb9d-5512-4815-bce3-8c9dc56ca4b4)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/a7f4d05b-3d5e-40f2-881a-3fa14c7dbcae)

***

 - Then, going back to each of our DHCP machines, we need to install the services to be run...

**sudo yum install dhcp**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/090cc0f1-009c-400b-bad7-d2c05a47e081)

***

 - Configure DHCP services...

**vi /etc/dhcp/dhcpd.conf**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/1fed5999-7d86-4e15-afc4-af6d879f4503)

***

 - We can then start our service on both machines! 

**systemctl start dhcpd**

 - Enable it on boot using...

**systemctl enable dhcpd**

 - From here, run the following commands...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/43335b47-a927-459f-b383-1ccb1585ca5d)

***

 - Lastly, we can change our windows workstations from static IP's to using automatically obtaining them from the DHCP service. 
 - After that we can run ipconfig /all to see the changes take affect.
 - The images below can show both of these being done...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/6ca91b33-63c0-411f-a366-60d4b6d4bdc1)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/6f2e268c-a890-4685-ac49-1eae7038c30a)

***

### Joining UTIL to Our Domain

 - We are once again starting up our workstation and using the 'nmtui' command to configure the networking settings shown below...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/83fe98a1-9989-46d0-9ad7-088e4a3cc889)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/fc09573d-9a95-4010-840b-274a723b6b1d)

***

 - We then went into MGMT1 to add our new workstation to our AD and our DNS

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/d453aa6e-2346-4565-80ae-5acf4f2d7908)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/0d9b0230-f793-4850-846a-0acc2e6c34b6)

***

 - On UTIL, we are then going to run a couple commands to install the realm package...

**yum update**

**yum install realmd**

**yum install oddjob oddjob-mkhomedir sssd samba-common-tools**

 - These commands will install all the necessary components to run this next set of commands...

**realm join squad.local -U Administrator**

**realm list**

 - Realm list will show us a successful join into the squad.local domain

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/9d5c5e14-fb8b-4f10-a046-d11ab16b8c75)

(OR you can see that UTIL-squad has appeared within our AD)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/b03bb4f2-6c4d-41c7-9cdb-0547366d2996)

***

### Configuring MGMT2

 - We are going to start by installing ansible on MGMT2 by running the following commands...

**cd /etc/netplan/**

**sudo nano 00-installer-config.yaml**

 - Add the following information...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/b2a944f8-e9f0-4195-a4e1-0e594f8c14ca)

***

 - Continue with these commands...

**sudo netplan try**

**sudo netplan apply**

**sudo nano /etc/hostname**

**hostname set-hostname mgmt2-squad**

**sudo nano etc/cloud/cloud.cfg**

 - Change preserve_hostname to **true**...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/c59c5b4d-08a8-4280-af80-2b4bba2e25f7)

***

 - Here are the final commands to run to finish setting up MGMT2

**sudo adduser squad-adm**

**sudo adduser deployer**

**sudo visudo**

 - Here's what it should look like...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/f0064966-0da8-4c6e-8222-d99b52f8e376)

***

### Configuring Ansible

 - We need to finish up our milestone by setting up Ansible on MGMT2
 - We made sure we are logged in as deployer
 - First create a directory for ansible...

**mkdir -p ansible/roles**

**cd ansible/**

(Now Ansible is ready to be installed)

**sudo apt-add-repository ppa:ansible/ansible**

**sudo apt update**

**sudo apt install ansible**

(Here we set up SSH Keypairs)

**ssh-keygen -t rsa -b 4096**

 - Here is what that looks like...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/dd6d8ea3-6150-4284-a963-361cca50b52d)

 - After this there are a few more commands to successfully get ansible up and running...

**ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@172.16.1.75**

**ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@172.16.1.10**

**ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@172.16.1.10**

**eval $(ssh-agent)**

**ssh-add -t 14400**

**sudo nano /etc/ansible/hosts**

(There is a great tutorial for how to configure at [Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-20-04))

 - You should be able to ping using ansible!

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/31d942dc-e4a8-42b9-8414-96ac02809626)

***

### Issues Along the Way for this Milestone

 - Had some issues with keypairing for ansible
 - Networking Diagram posed issues with the code
 - UML code would be altered and would display black-screen

***

## MILESTONE 3

 - Incorporating the following GitHub features: Wiki, Issues, Labels, Milestones and Boards
 - Docker service is deployed
 - DFS based profiles
 - Ansible Services
 - Ansible Users
 - Group Policy completed
 - Final Documentation Complete
**AND**
 - A video showing all we have completed.

***

### Configuring Docker

 - First thing to do on our list was configure our Docker Machine
 - First change the hostname of the machine within the following files:
**vi /etc/hostname**
**vi /etc/hosts**
 - Then go ahead and create the PTR and A records for the Docker-squad machine
 - It should look like this...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/6a7112f2-49e1-4ddb-81bd-d862c812bed0)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/566f8e97-26c7-4061-b50d-ee7ced3d2da1)

***

 - Be sure to run **sudo apt update** and **sudo apt install network-manager** to ensure access to nmtui instead of using netplan
 - Then edit the /etc/resolv.conf file so we can locate our nameservers and domain... like so...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/ed39d692-6ef2-4e99-8d7a-190f99ab6552)

 - After this our netplan yaml file can be changed to this...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/3d685c43-b9e2-4458-8868-2eeefe4b8a1b)

 - Be sure to **sudo netplan apply** to make sure changes take effect

***

### Joining Docker and UTIL to our Ansible Domain

 - Create a deployer user on both boxes as the first step
 - on the UTIL box, user the **useradd** command, which will then create a home directory for the user
 - We use the **adduser** command on the Docker box to skip over this.

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/d1e9d790-3c63-407a-8df5-18b23715585a)

 - Afterwards create a keypair on both boxes using the **ssh-copy-id** command 
 - Add them both to our ansible inventory.txt file, which then allows us to ansible to all linux workstations inside our domain.
 - It should look like this...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/9032a101-53b4-4b05-b361-f708a7adf293)

***

### ALL DOMAIN IS ANSIBLE JOINED

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/662b1b34-d6a6-4e3d-a8d4-e3420ecaef7d)

***

### Docker Download and Installation

 - After fully configuring docker, we can then download the actual docker service onto it
 - We used the following links to help out: [Digitalocean.com Community - How To Install and Use Docker on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

***

 - We chose to run MONGODB as our container
 - Start by pulling the image using this command:
**docker pull mongo:latest**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/2a5a9bb9-b75a-4c91-aa8d-b7b219dfc7d5)

 - Once the pull is complete, we will create a directory for mongo with the following commands:
**mkdir mongodir**
**cd mongodir**
 - Then run the image with this code:
**docker run -d -p 2717:27017 -v ~/mongodir:/data/db –name squadmongo mongo:latest**
 - Check to see that the image is running with **docker ps**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/92577a34-88c2-4b57-9d71-0bbe9b630018)

***

 - Mongo should be accessible over a webpage now

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/e3a4e262-d94f-492e-b93e-02c3c813be1d)

OR

 - run the following commands in docker cli:
**docker exec -it squadmongo bash**
**mongosh**
 - The first command brings us to our container while the second allows us to access DB

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/852a64e2-3f93-41c0-8dcf-98d1b731c250)

***

### Linux-adm Security Group Creation

 - Create a group within both nameservers in AD USERS AND COMPUTERS

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/2bb7339f-0e98-4b8e-8f5b-163d2c1117ed)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/4638531c-1720-4095-80af-bb51fa2c47bd)

***

 - Then we created a test user named linux-domain-user and added it to this group
 - Alter the sudoers file with the following command:
**sudo visudo**
 - Add the following line to the bottom:

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/52749c27-0ebb-49f9-aab5-f020dc4b1571)

 - Add the user to the wheel group as well

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/26b9da9b-6b36-4440-9390-dcad79124e7d)

 - After all this we will have a domain account that can log into sudo on a linux machine!

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/e735d506-e5f9-47ab-bb8a-b968994ac3bf)

***

### Create a Domain Group Policy that Allows W1 and W2 to Remote Desktop Between One Another

 - Start by going into server manager and installing group policy manager onto the MGMT machine

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/f4dd180d-6ca7-452b-bd82-c8b53e658f49)

 - After create a new group in the AD

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/2e420534-bdba-48cf-a82a-47b55e922222)

 - We created the group policy
 - Then link it to this group...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/3ab3da69-073a-471a-9afa-29d0c7a03d54)

***

 - Then, go to: Computer Config > Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections
 - Enable the following rule...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/d2086054-6bfe-4e31-9741-22d934071e15)

 - Tie this rule to both of our workstations

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/c6fd55ce-29b9-4f17-acaa-16ed7eb58c58)

***

 - Enable this rule on both workstations...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/0d8aa841-7233-4a05-a269-d6427911b675)

***

 - When prompted for an account to join with, use the administrative one
 - Here are images of both workstations displaying the correct output

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/b5893ad7-ec95-4977-9b1b-1788131865e1)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/7a86fba0-d3a9-4624-8679-380749018a68)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/17046cce-6eb2-46bb-adde-47f48e509dfd)

***

### Group Policy that Applies Corporate Wallpaper to W1 and W2 and MGMT

 - First we need to prep DFS1 and DFS2 workstations with sconfig
 - Input the following on both machines respectively

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/5351dee5-b001-4e1d-9bf6-56c432f3ee32)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/db27de79-0277-42ee-a42b-c50ede1241c9)

***

 - Then go ahead and open server manager to add the File Service Tools and File Server Resource Manager Tools to MGMT
 - Also add File Server and File Server Resource Manager on both FS machines

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/ae76d2f3-1c2f-445e-9f79-98e0905f9e43)

 - Run the following command on both FS boxes
**netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes**
 - Then go back to MGMT and head into Server Manager > File and Storage Services, and create a new SMB quick share and tie it to the DFS1 Box.

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/04b1cf43-8cd9-494a-9247-033f3bf35dc6)

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/13a0f0e1-073a-4e74-a811-b959f52a3c89)

 - Then add our corporate image to share and set it as the wallpaper for W1 and W2. 
 - We were unable to edit it on MGMT because windows is required and must be activated to do so.

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/c1ab69ce-2010-4885-89c2-cba048878a39)

***

### Install APT Package using Ansible

 - We need to first write up a playbook so we can install packages we need...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/bc5f4aa0-5d17-4b41-9fe2-c4d14c3a4bd4)

 - Then we can run it against our inventory.txt so we can deploy it on the right hosts...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/7ed956ef-b1fe-4f02-8425-0c6cc55c58dd)

 - use this command to run the playbook
**ansible-playbook -i inventory.txt –ask-become-pass apt_package.yml** 
 - Then use the **--ask-become-pass** so we can specify our root user login password for our Docker machine
 - The playbook should run smoothly after this

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/54d951a5-a780-4306-a28e-b73280755bf0)

 - You can also see that the python3 package is available to us on our Docker box...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/1e988985-cf8c-4ea9-9b44-4e70edb30ef1)

***

### Install YUM Package Using Ansible

 - Write up another playbook so we can install the packages we want

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/c56112e4-28e0-4610-86ae-b8df8354abae)

 - We will once again run it against inventory.txt

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/729bcf91-4250-47ef-8139-61470a5924f8)

 - And here is the playbooks syntax

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/37f8b46c-57d5-4bd8-869f-338c428cea14)

 - After this you can see that we have nginx installed on UTIL...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/5ce43807-ea43-4643-ac27-76bbd23f1f5e)

***

### Linux Local User Using Ansible

 - Here is the playbook syntax to add a local linux user with Ansible...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/0beb805a-cdd8-472a-8ac7-d9d885b2c48e)

 - after running it, we will get this output...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/f1d6ce0a-6ea7-467e-9c91-54436baa1f7e)

 - After this you can see that the user "Bob" now exists on UTIL

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/05458144-d2a1-4bd1-af6b-f548d4bf895b)

***

### Windows Domain User Using Ansible

 - We are installing the htop command to monitor our resource usage
 - We do not currently possess the command on our UTIL Machine
 - First we must create our ansible playbook to install it

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/7ea5803a-1a02-459d-a314-c4781901004e)

 - We will execute it by running the following command:
**ansible-playbook -i inventory.txt util_htop.yml**

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/de93737b-c90d-440c-b359-6be1ada0b78d)

 - Now when we run the htop command on UTIL, we are brought to its resource management screen

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/5577fbaa-5713-41d2-bdd3-03ed95ce6be7)

***

 - We also need to Create a domain group policy that moves W1 and W2 user profiles and home directories to a DFS share
 - We first need to create a new GPO within both W1 and W2 OU
 - Then we need to edit this policy by following the next steps:
 - Go into the Folder Redirection Tab...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/43088d06-f886-4d84-a159-bc993851cafc)

 - Instruct the folders containing our user profiles and home directories to be redirected to our DFS share...

![image](https://github.com/hbalmes56/SYS-265/assets/113155772/6aefd339-e6a3-4677-8d0a-73be61f658ee)

***

