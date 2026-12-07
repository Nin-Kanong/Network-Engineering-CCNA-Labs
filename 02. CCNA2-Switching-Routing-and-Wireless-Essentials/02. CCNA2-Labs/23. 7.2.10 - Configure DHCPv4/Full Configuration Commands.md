<h1 align="center"> Full Configuration Commands.md </h1>



---


## R1 - DHCP Relay Agent
````
enable
configure terminal
hostname R1
no ip domain-lookup

interface gigabitEthernet 0/0
description R1-LAN
ip address 192.168.10.1 255.255.255.0
ip helper-address 10.1.1.2
no shutdown
exit

interface serial 0/0/0
description WAN_TO_R2
ip address 10.1.1.1 255.255.255.252
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.1.1.2

line console 0
logging synchronous
exit

end
write memory
````

----------


## R2 - DHCP Server and DHCP Client

````
enable
configure terminal
hostname R2
no ip domain-lookup

service dhcp

interface gigabitEthernet 0/0
description DNS_SERVER_LAN
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
description CONNECTION_TO_ISP
ip address dhcp
no shutdown
exit

interface serial 0/0/0
description WAN_TO_R1
ip address 10.1.1.2 255.255.255.252
no shutdown
exit

interface serial 0/0/1
description WAN_TO_R3
ip address 10.2.2.2 255.255.255.252
no shutdown
exit

ip route 192.168.10.0 255.255.255.0 10.1.1.1
ip route 192.168.30.0 255.255.255.0 10.2.2.1

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10

ip dhcp pool R1-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.254
exit

ip dhcp pool R3-LAN
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.20.254
exit

line console 0
logging synchronous
exit

end
write memory
````


-----



## R3 - DHCP Relay Agent
````
enable
configure terminal
hostname R3
no ip domain-lookup

interface gigabitEthernet 0/0
description R3-LAN
ip address 192.168.30.1 255.255.255.0
ip helper-address 10.2.2.2
no shutdown
exit

interface serial 0/0/1
description WAN_TO_R2
ip address 10.2.2.1 255.255.255.252
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.2.2.2

line console 0
logging synchronous
exit

end
write memory
````

-------



## Configuration Commands for the Original PKA Activity Only

### R1
````
enable
configure terminal
interface gigabitEthernet 0/0
ip helper-address 10.1.1.2
exit
end
write memory
````

### R2
````
enable
configure terminal

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10

ip dhcp pool R1-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.254
exit

ip dhcp pool R3-LAN
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.20.254
exit

interface gigabitEthernet 0/1
ip address dhcp
no shutdown
exit

end
write memory
````

### R3
````
enable
configure terminal
interface gigabitEthernet 0/0
ip helper-address 10.2.2.2
exit
end
write memory
````


------
