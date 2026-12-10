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



-----------




## **Configuration Commands Explanation**

| Command                                                | Description                                                                 |
| ------------------------------------------------------ | --------------------------------------------------------------------------- |
| `enable`                                               | Enters privileged EXEC mode.                                                |
| `configure terminal`                                   | Enters global configuration mode.                                           |
| `hostname R1`                                          | Changes the router hostname to R1.                                          |
| `hostname SW1`                                         | Changes the switch hostname to SW1.                                         |
| `hostname SW2`                                         | Changes the switch hostname to SW2.                                         |
| `no ip domain-lookup`                                  | Prevents unwanted DNS lookups when incorrect commands are entered.          |
| `service dhcp`                                         | Enables DHCP server and relay services on the router.                       |
| `ip routing`                                           | Enables routing between different IP networks.                              |
| `interface fastEthernet 0/0`                           | Enters configuration mode for router interface Fa0/0.                       |
| `interface fastEthernet 0/1`                           | Enters configuration mode for router interface Fa0/1.                       |
| `description CONNECT_TO_SW1`                           | Identifies the interface connected to SW1.                                  |
| `description CONNECT_TO_SW2`                           | Identifies the interface connected to SW2.                                  |
| `ip address 192.168.1.1 255.255.255.0`                 | Configures the default gateway IP address for LAN1.                         |
| `ip address 192.168.2.1 255.255.255.0`                 | Configures the default gateway IP address for LAN2.                         |
| `no shutdown`                                          | Administratively enables an interface.                                      |
| `ip dhcp excluded-address 192.168.1.1 192.168.1.9`     | Excludes IP addresses `.1` through `.9` from LAN1 DHCP allocation.          |
| `ip dhcp excluded-address 192.168.1.201 192.168.1.254` | Excludes IP addresses `.201` through `.254` from LAN1 DHCP allocation.      |
| `ip dhcp excluded-address 192.168.2.1 192.168.2.9`     | Excludes IP addresses `.1` through `.9` from LAN2 DHCP allocation.          |
| `ip dhcp excluded-address 192.168.2.201 192.168.2.254` | Excludes IP addresses `.201` through `.254` from LAN2 DHCP allocation.      |
| `ip dhcp pool LAN1`                                    | Creates a DHCP pool named LAN1.                                             |
| `ip dhcp pool LAN2`                                    | Creates a DHCP pool named LAN2.                                             |
| `network 192.168.1.0 255.255.255.0`                    | Defines the DHCP network and subnet mask for LAN1.                          |
| `network 192.168.2.0 255.255.255.0`                    | Defines the DHCP network and subnet mask for LAN2.                          |
| `default-router 192.168.1.1`                           | Provides the default gateway to LAN1 DHCP clients.                          |
| `default-router 192.168.2.1`                           | Provides the default gateway to LAN2 DHCP clients.                          |
| `dns-server 8.8.8.8`                                   | Assigns Google Public DNS to DHCP clients.                                  |
| `lease 1`                                              | Sets the DHCP lease duration to one day (24 hours).                         |
| `vlan 10`                                              | Creates VLAN 10.                                                            |
| `vlan 20`                                              | Creates VLAN 20.                                                            |
| `name LAN1`                                            | Assigns the name LAN1 to VLAN 10.                                           |
| `name LAN2`                                            | Assigns the name LAN2 to VLAN 20.                                           |
| `interface gigabitEthernet 0/1`                        | Enters configuration mode for the switch interface connected to R1.         |
| `interface gigabitEthernet 0/3`                        | Enters configuration mode for the switch interface connected to a computer. |
| `description CONNECT_TO_R1_FA0/0`                      | Identifies the connection to router R1 Fa0/0.                               |
| `description CONNECT_TO_R1_FA0/1`                      | Identifies the connection to router R1 Fa0/1.                               |
| `description CONNECT_TO_PC1`                           | Identifies the interface connected to PC1.                                  |
| `description CONNECT_TO_PC2`                           | Identifies the interface connected to PC2.                                  |
| `switchport mode access`                               | Configures the interface as an access port.                                 |
| `switchport access vlan 10`                            | Assigns the switch port to VLAN 10.                                         |
| `switchport access vlan 20`                            | Assigns the switch port to VLAN 20.                                         |
| `spanning-tree portfast`                               | Allows an access port to enter the forwarding state immediately.            |
| `spanning-tree bpduguard enable`                       | Places the port into an err-disabled state if it receives a BPDU.           |
| `interface vlan 10`                                    | Creates or configures the VLAN 10 Switch Virtual Interface (SVI).           |
| `interface vlan 20`                                    | Creates or configures the VLAN 20 Switch Virtual Interface (SVI).           |
| `ip address 192.168.1.2 255.255.255.0`                 | Assigns the management IP address to SW1.                                   |
| `ip address 192.168.2.2 255.255.255.0`                 | Assigns the management IP address to SW2.                                   |
| `ip default-gateway 192.168.1.1`                       | Configures the management default gateway for SW1.                          |
| `ip default-gateway 192.168.2.1`                       | Configures the management default gateway for SW2.                          |
| `exit`                                                 | Returns to the previous configuration mode.                                 |
| `end`                                                  | Returns directly to privileged EXEC mode.                                   |
| `write memory`                                         | Saves the running configuration to the startup configuration.               |



----------------------
