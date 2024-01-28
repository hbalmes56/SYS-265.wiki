This weeks lab was a basic setup of the WKS01, AD01, FW01, and MGMT01 environments.

- The lab started with a setup of PfSense, and basic configuration of that, which was available through a hyperlink in the lab. PfSense is making more sense to me after doing it again... and I remembered most of the setup. 
- Default IP's were assigned for the environments. I also went through and put all the workstations on the LAN, as that is a solid first step to take when configuring.
- Did IP connection on the workstations that required it, and set default gateways and DNS servers to those as well. 
- Worked with the command sconfig to configure ad01 and mgmt01
- needed to make sure internet was up and running on mgmt01 before fulfilling the sconfig command. 
- Domain users and -adm accounts were added into the mix, as well as forward and reverse lookup zones. 
- After that I was able to join wks01 to the domain and complete the necessary commands for the deliverables.

- slight confusion with the initial mgmt01 setup, as I was trying to adjust network settings through sconfig, instead of going to the actual internet settings. 
- also needed to add -adm accounts, and forgot that was a step, so I was stuck for a moment when switching accounts.
- PTR command confused me for a while, but I managed to find helpful sources to fix that.