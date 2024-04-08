# FINAL PROJECT

 - You and your team are going to build a medium-sized enterprise from scratch for a client over a period of some weeks. 
 - Your team will demonstrate your integration efforts to a client’s manager as part of user acceptance testing in a series of two milestones and a Final Deliverable. 

***

## Milestone 1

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

