
<h1 align="center"> Full Configuration Commands </h1>




--------



## SW1 - Configuration Commands
Role: VTP Server + Primary Root Bridge + EtherChannel Po1 and Po2.

````
enable
configure terminal
hostname SW1
no ip domain-lookup

vtp domain ENTERPRISE
vtp password Network123
vtp version 2
vtp mode server

vlan 10
name IT
exit

vlan 20
name HR
exit

vlan 30
name FINANCE
exit

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 4096
spanning-tree vlan 10 priority 4096
spanning-tree vlan 20 priority 4096
spanning-tree vlan 30 priority 4096

interface range fastEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode active
no shutdown
exit

interface port-channel 1
description LACP-TO-SW2
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/3 - 4
switchport mode trunk
channel-group 2 mode active
no shutdown
exit

interface port-channel 2
description LACP-TO-SW3
switchport mode trunk
no shutdown
exit

end
write memory
````


## SW2 - Configuration Commands
Role: VTP Client + Secondary Root Bridge + EtherChannel Po1 and Po3 + Access Ports.

````
enable
configure terminal
hostname SW2
no ip domain-lookup

vtp domain ENTERPRISE
vtp password Network123
vtp version 2
vtp mode client

interface range fastEthernet 0/1 - 2
switchport mode trunk
channel-group 1 mode active
no shutdown
exit

interface port-channel 1
description LACP-TO-SW1
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/3 - 4
switchport mode trunk
channel-group 3 mode active
no shutdown
exit

interface port-channel 3
description LACP-TO-SW3
switchport mode trunk
no shutdown
exit

interface fastEthernet 0/5
description PC1-IT
switchport mode access
switchport access vlan 10
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

interface fastEthernet 0/6
description PC2-HR
switchport mode access
switchport access vlan 20
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

interface fastEthernet 0/7
description PC3-FINANCE
switchport mode access
switchport access vlan 30
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 8192
spanning-tree vlan 10 priority 8192
spanning-tree vlan 20 priority 8192
spanning-tree vlan 30 priority 8192

end
write memory
````


## SW3 - Configuration Commands
Role: VTP Client + Normal Bridge + EtherChannel Po2 and Po3 + Access Ports.
````
enable
configure terminal
hostname SW3
no ip domain-lookup

vtp domain ENTERPRISE
vtp password Network123
vtp version 2
vtp mode client

interface range fastEthernet 0/1 - 2
switchport mode trunk
channel-group 2 mode active
no shutdown
exit

interface port-channel 2
description LACP-TO-SW1
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/3 - 4
switchport mode trunk
channel-group 3 mode active
no shutdown
exit

interface port-channel 3
description LACP-TO-SW2
switchport mode trunk
no shutdown
exit

interface fastEthernet 0/5
description PC4-IT
switchport mode access
switchport access vlan 10
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

interface fastEthernet 0/6
description PC5-HR
switchport mode access
switchport access vlan 20
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

interface fastEthernet 0/7
description PC6-FINANCE
switchport mode access
switchport access vlan 30
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

spanning-tree mode rapid-pvst
spanning-tree vlan 1 priority 32768
spanning-tree vlan 10 priority 32768
spanning-tree vlan 20 priority 32768
spanning-tree vlan 30 priority 32768

end
write memory
````



------------
