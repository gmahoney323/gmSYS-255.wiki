# SYS-255 Tech Journal


## pfsense configuration
* Leave setup wizard blank except:
1. Hostname: fw1-grant
2. Domain: grant.local
3. Primary DNS: 8.8.8.8
4. Uncheck block private networks

## Lab 01 Notes 1/23/2022
* Upstream address - address of a server that provides service to another server
* DHCP - dynamic host configuration protocol (not used in this lab)
* WAN - Wide Area Network
* LAN address is 10.0.5.2
* VM's network is the fw01 network

## Lab 02 Notes 1/30/2022
* to change ipv4 config on vm:
1. right click on ethernet icon in the bottom right
2. go to ethernet tab in settings
3. click on ethernet0, properties
4. select ipv4 from the list
5. enter corresponding ipv4 information and save
* anytime a new system joins the domain, it must refer to the domains dns server
 * make sure to update a system's dns to match the new domain
* domain admins have power over AD domain, but local admins have power over items in the OS but not the AD domain
* shared admin accounts should be avoided at all costs

## Lab 03 Notes 2/6/2022
* Useful Linux commands:
    * man [command] - display information about command
    * mkdir - make new directory
    * pwd - display current working directory
    * cat - list file contents
    * chown - change owner of file
    * echo - move data into file

## Nmtui
### setting up a connection
* type nmtui
* edit connection
* set ipv4 configuration to manual
* set the assigned ip address, gateway, dns server, and search domains according to network assignments
* navigate to and press ok
* save changes by exiting nmtui

## Linux File Permissions
* chown - change ownership of a file
* useradd - add a new user
* groupadd - add a new group
* chgrp - change the group that a file/directory belongs to
* chmod - change file permissions
    * example: chmod o-rwx /exampledir/ = remove (r)ead, (w)rite, and e(x)ecute from (o)ther users

## Securing SSH
### How to prevent root login using ssh
* nano /etc/ssh/sshd_config
* scroll down to PermitRootLogin yes
* change yes to no
* uncomment the line by removing the beginning #

## Lab 04 Notes 2/13/2022
* DHCP
    * reserves a range of ip addresses to assign to clients using DHCP
    * discover -> offer -> request -> acknowledge
        * first packet sent is broadcasted DHCP discover from the client
        * second packet is DHCP offer sent from the server, offering a lease to the client
        * third packet is a DHCP request, requesting the address offered in the offer message
        * fourth packet is a DHCP acknowledgement

## Exam Study plan
* Lectures / Readings
    * Module 2
        * DNS / ADDS: https://docs.google.com/presentation/d/1dLnwyVvDKfKANSaX-sB0j8CPt2KHlumnlUib_xDbRWo/edit#slide=id.p
        * Story of Linux: https://www.youtube.com/watch?v=XMm0HsmOTFI
        * Mastering Windows Server 2019
    * Module 3
        * Linux: https://docs.google.com/presentation/d/1zqbklKmIdlrFBm6SceYJxk_getvmBTmk3tgmWwnrQHM/edit
        * DHCP Explained: https://www.youtube.com/watch?v=S43CFcpOZSI
    * Module 4
        * DHCP + SSH + Linux Permissions: https://docs.google.com/presentation/d/1771y_k4uFgXqfzB1I5qwT9X9tJ4Z3AcTQPAYE8-Dkss/edit#slide=id.g26a81aa544_0_150
    * Module 5
        ADDS-Group Policy: https://docs.google.com/presentation/d/1_RdqIv23B6bxD-3qNuOv9PpW3QkYjENbWlGu89tkYEo/edit#slide=id.p3
* Study plan
    * Review the lecture slides
    * Review submitted labs
        * Where did I answer wrong frequently?
        * Which areas did I succeed
        * Are there any lab topics I am still unfamiliar with
            * If so, then review the relevant chapter/slide for this problem

## Lab 6
* https://activedirectorypro.com/map-network-drives-with-group-policy/
* Mapping drives using GPO
    * Open group policy management 
    * create GPO in this domain and link it here
    * Edit GPO
    * Drive maps
    * New > Mapped drive
    * Set location to desired drive
    * Common tab, targeting
    * Select OU to be targeted (Sales)
    * Apply and reboot computer

## Apache Lab
* install realmd:
`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`
* when joining a domain, you must use the domain admin username to login, not the local admin or root
* to join a realm:
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`
* to list the realms for this device:
`realm list`
* apache
    * install httpd
    * add a port to the firewall: 
`firewall-cmd --permanent -add-port=PORT/tcp`
    * list allowed ports by firewall: 
`firewall-cmd --list-all`

