<h1 align="center"> Full Configuration Commands </h1>




----


## SW1 - Configuration Commands
Role: Primary Root Bridge.
````
enable
configure terminal
hostname SW1

spanning-tree mode pvst
spanning-tree vlan 1 priority 4096

interface range fastEthernet 0/1 - 2
switchport mode trunk
no shutdown
exit

end
write memory
````


-----



## SW2 - Configuration Commands
Role: Secondary Root Bridge.
````
enable
configure terminal
hostname SW2

spanning-tree mode pvst
spanning-tree vlan 1 priority 8192

interface range fastEthernet 0/1 - 2
switchport mode trunk
no shutdown
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 1
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

end
write memory
````


-----

## SW3 - Configuration Commands
Role: Normal Switch.
````
enable
configure terminal
hostname SW3

spanning-tree mode pvst
spanning-tree vlan 1 priority 32768

interface range fastEthernet 0/1 - 2
switchport mode trunk
no shutdown
exit

interface fastEthernet 0/3
switchport mode access
switchport access vlan 1
spanning-tree portfast
spanning-tree bpduguard enable
no shutdown
exit

end
write memory
````


----------------
