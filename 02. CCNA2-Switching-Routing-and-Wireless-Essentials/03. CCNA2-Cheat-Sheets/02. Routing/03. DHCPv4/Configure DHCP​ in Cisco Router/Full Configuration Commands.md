<h1 align="center"> Full Configuration Commands </h1>





----

## DHCP-Server - full Configuration
````
enable
configure terminal
hostname DHCP-Server
no ip domain-lookup
service dhcp

interface fastEthernet 0/0
description CONNECTION_TO_SW1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface fastEthernet 0/1
description CONNECTION_TO_SW2
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10

ip dhcp pool LAN1
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit

ip dhcp pool LAN2
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
dns-server 8.8.8.8
exit

line console 0
logging synchronous
exit

end
write memory
````



## SW1 - Full Configuration

````
enable
configure terminal
hostname SW1
no ip domain-lookup

interface range fastEthernet 0/1 - 3
switchport mode access
switchport access vlan 1
spanning-tree portfast
no shutdown
exit

interface fastEthernet 0/4
description CONNECTION_TO_DHCP_SERVER
switchport mode access
switchport access vlan 1
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````





## SW2 - Full Configuration

````
enable
configure terminal
hostname SW2
no ip domain-lookup

interface range fastEthernet 0/2 - 4
switchport mode access
switchport access vlan 1
spanning-tree portfast
no shutdown
exit

interface fastEthernet 0/1
description CONNECTION_TO_DHCP_SERVER
switchport mode access
switchport access vlan 1
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````



-----------
