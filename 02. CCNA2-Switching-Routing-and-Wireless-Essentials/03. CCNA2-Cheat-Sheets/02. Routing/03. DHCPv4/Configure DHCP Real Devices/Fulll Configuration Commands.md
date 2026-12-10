<h1 align="center"> Fulll Configuration Commands </h1>


---


## Router R1 - Full Configuration

````
enable
configure terminal

hostname R1
no ip domain-lookup
service dhcp
ip routing

interface fastEthernet 0/0
 description CONNECT_TO_SW1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit

interface fastEthernet 0/1
 description CONNECT_TO_SW2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit

ip dhcp excluded-address 192.168.1.1 192.168.1.9
ip dhcp excluded-address 192.168.1.201 192.168.1.254

ip dhcp excluded-address 192.168.2.1 192.168.2.9
ip dhcp excluded-address 192.168.2.201 192.168.2.254

ip dhcp pool LAN1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 lease 1
 exit

ip dhcp pool LAN2
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
 lease 1
 exit

end
write memory
````




----



## Switch SW1 - Full Configuration

````
enable
configure terminal

hostname SW1
no ip domain-lookup

vlan 10
 name LAN1
 exit

interface gigabitEthernet 0/1
 description CONNECT_TO_R1_FA0/0
 switchport mode access
 switchport access vlan 10
 no shutdown
 exit

interface gigabitEthernet 0/3
 description CONNECT_TO_PC1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
 exit

interface vlan 10
 ip address 192.168.1.2 255.255.255.0
 no shutdown
 exit

ip default-gateway 192.168.1.1

end
write memory
````


----


## Switch SW2 - Full Configuration

````
enable
configure terminal

hostname SW2
no ip domain-lookup

vlan 20
 name LAN2
 exit

interface gigabitEthernet 0/1
 description CONNECT_TO_R1_FA0/1
 switchport mode access
 switchport access vlan 20
 no shutdown
 exit

interface gigabitEthernet 0/3
 description CONNECT_TO_PC2
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
 exit

interface vlan 20
 ip address 192.168.2.2 255.255.255.0
 no shutdown
 exit

ip default-gateway 192.168.2.1

end
write memory
````
















































