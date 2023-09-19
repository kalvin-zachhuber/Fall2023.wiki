1. To start off, one must create a file name under the following directory: /etc/sysconfig/network-scripts/ifcfg-eth0

2. Upon opening the file, you must change the boot protocol from DHCP to STATIC

3. Then, manually set the network address, netmask, default gateway, and dns addresses 

4. Save the file before closing out of it

5. Restart the network using the sudo systemctl command

6. use ifconfig to view your IP.