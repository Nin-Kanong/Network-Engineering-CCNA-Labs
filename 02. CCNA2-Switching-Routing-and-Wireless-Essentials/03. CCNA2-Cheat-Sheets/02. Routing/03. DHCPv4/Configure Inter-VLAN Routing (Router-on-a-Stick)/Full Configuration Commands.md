<h1 align="center"> Full Configuration Commands.md </h1>


---


## SW1 - Full Configuration

````
enable
configure terminal
hostname SW1
no ip domain-lookup
no ip routing

spanning-tree mode pvst

vlan 2
name Sales
exit

vlan 3
name EGR
exit

interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 2
spanning-tree portfast
no shutdown
exit

interface range fastEthernet 0/4 - 5
switchport mode access
switchport access vlan 3
spanning-tree portfast
no shutdown
exit

interface fastEthernet 0/24
description TRUNK_TO_R1
switchport
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,3
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````


### SW1 - Verification Commands
````
terminal length 0
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
show cdp neighbors
show running-config
````



----


## R1 - Full Configuration

````
enable
configure terminal
hostname R1
no ip domain-lookup

interface fastEthernet 0/0
description TRUNK_TO_SW1
no ip address
no shutdown
exit

interface fastEthernet 0/0.2
description SALES_VLAN_2
encapsulation dot1Q 2
ip address 10.10.10.100 255.255.255.0
exit

interface fastEthernet 0/0.3
description EGR_VLAN_3
encapsulation dot1Q 3
ip address 20.20.20.100 255.255.255.0
exit

line console 0
logging synchronous
exit

end
write memory
````


----



### R1 - Verification Commands
````
terminal length 0
show ip interface brief
show ip route
show ip arp
show running-config
````




--------------------------------
