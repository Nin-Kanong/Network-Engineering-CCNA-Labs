
<h1 align="center"> Full Configuration Commands </h1>


------


## SW1 - Full configuration
````
enable
configure terminal
hostname SW1
no ip domain-lookup

interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 1
channel-group 1 mode active
no shutdown
exit

interface port-channel 1
description LACP_TO_SW2
switchport mode access
switchport access vlan 1
no shutdown
exit

interface fastEthernet 0/3
description CONNECTION_TO_PC1
switchport mode access
switchport access vlan 1
spanning-tree portfast
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````


## SW2 - Full configuration
````
enable
configure terminal
hostname SW2
no ip domain-lookup

interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 1
channel-group 1 mode passive
no shutdown
exit

interface port-channel 1
description LACP_TO_SW1
switchport mode access
switchport access vlan 1
no shutdown
exit

interface fastEthernet 0/3
description CONNECTION_TO_PC2
switchport mode access
switchport access vlan 1
spanning-tree portfast
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````




## verification commands
````
terminal length 0
show etherchannel summary
show etherchannel detail
show etherchannel port-channel
show etherchannel load-balance
show lacp neighbor
show interfaces port-channel 1
show interfaces status
show spanning-tree
show vlan brief
show running-config
````

------
