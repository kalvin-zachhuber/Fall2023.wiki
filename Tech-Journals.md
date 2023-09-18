Kalvin Zachhuber 
Professor Eastman 
SysAdmin 
9-4-2023 

**Environmental Lab**

In this lab, we used VM horizon to connect to a lab computer remotely, and then used VMsphere to open up virtual machines from that computer. Using a windows ten and a pfsense VM, we created a firewall, connected a virtual machine to the internet, created a user with admin level privileges, and used a couple familiar commands to test things like correct ip configuration, host system name and others. Most things in this lab came fairly easily to me, with the hardest things being locating niche system configuration tabs within windows or vm sphere, specifically the manual IP routing. Something I had trouble understanding was how the FW0 functioned as a firewall, and how we ended up connecting the wks to an internet connection through said firewall.  

Kalvin Zachhuber
Professor Eastman 
SysAdmin 
9-11-2023 

**DNS + ADDS Role Lab**

USING SAME BASIC PASSWORD FOR ALL PASSWORD PROMPTS, RECOVERY PASSWORD IS COMPLEX 

In this lab, we did things like create our own domain, create users within this domain and assign them admin privileges or keep them at low privilege, connect alternate workstations to the domain and use the low privilege accounts to log in on that alternate workstation, as well as routing internet some more and manually connecting DNS' through this IP config. 
When creating a second account, the non ADM one, I was met with the issue of there already being a kalvinzachhuber already, but Hadley Balmes helped me with it by renaming my ADMIN account and putting in a (adm) on the end resolved this issue. 
Another thing I encoutered was in attempting to put my WKS01 workstation on my domain, I wasn't able to just enter kalvin. It worked when I entered kalvin.local however. 


Kalvin Zachhuber 
Professor Eastman 
Sys Admin 
9-18-2023 

** Linux Lab ** 

In this lab, we added another device to our DNS by adding its A and PTR file to the DNS manager. This took me a moment to find where everything was, but once I did it was easily recallable. We learned commands and how to move through directories remotely within linux, how to create directories, how to look at command history, as well as wipe this history. One command that took me a minute to figure out was the SSH command. When using it within powershell (x86) or ISE it would not work, but when using plain regular old powershell it did. Interesting!


