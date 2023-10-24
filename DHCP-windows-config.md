Kalvin Zachhuber
Professor Eastman
SYS 255
10-24-2023 
**Windows DHCP Config**

After going into server manager and downloading the dhcp server onto FS01, as well as the remote management tools onto AD01. Going into the DHCP manager log area, I created a new ipv4 scope with the range of 10.0.5.9 - 10.0.5.30. I finished the setup wizard and returned to my WKS device and switched it from static to an automatically assigned address from the DNS server 10.0.5.6. I was able to view my lease in the DHCP manager, and everything worked fine!