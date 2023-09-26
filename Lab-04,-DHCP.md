Kalvin Zachhuber 
Professor Eastman 
Sys Admin 
9-26-2023 

**Lab 04 DHCP**

In this lab, we connected the DHCP service onto our dhcp workstation. This allowed our WKS01 to come off of static routing for the internet, and use DHCP to find and lease itself its own IP. We used the ipconfig /release and ipconfig /renew commands to get rid of and re-lease an IP address, as well as looked into how we can change how long our leases will last for that unique IP. The two issues I ran into in this lab were saving the dhcp.conf file, as well as logging into PFsense to change how long our leases would last. 