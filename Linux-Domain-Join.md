Kalvin Zachhuber 
Professor Eastman 
SYS 255
10-23-2023
**Linux Domain Join**

In this lab we joined our primarily windows domain from a linux device (through ssh) and were able to log into the linux device with our domain accounts (not any with root permissions as we disabled this). After using the 
sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd command we were able to join the domain with our ADM account. 