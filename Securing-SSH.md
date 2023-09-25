Kalvin Zachhuber 
Professor Eastman 
Sys Admin 
9-25-2023 


**Securing SSH**

In this assignment, we used the nano /etc/ssh/sshd_config command to access the SSH's configurations and what it allows to connect to it. We changed the PermitRootLogin value from yes to no, and un-commented it by removing the # before it. Any root account or user will have a UID value of 0, and by prohibiting any connection from a user with this UID, you prohibit any root users joining remotely.