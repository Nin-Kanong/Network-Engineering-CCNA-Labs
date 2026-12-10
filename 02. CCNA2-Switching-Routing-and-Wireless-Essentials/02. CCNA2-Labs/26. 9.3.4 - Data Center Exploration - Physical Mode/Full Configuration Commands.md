<h1 align="center"> Full Configuration Commands.md </h1>


---

## DC1_MasterSwitchA - Full Configuration Commands

````

````



----

## DC1_MasterSwitchB - Full Configuration Commands
````
enable
configure terminal

interface range fastEthernet 0/23 - 24
switchport mode trunk
switchport trunk native vlan 99
channel-group 6 mode active
no shutdown
exit

interface port-channel 6
switchport mode trunk
switchport trunk native vlan 99
no shutdown
exit

end
write memory
````

----

## DC1R5_SwitchA — Full Configuration Commands

````
enable
configure terminal
hostname DC1R5_SwitchA

interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk native vlan 99
channel-group 1 mode passive
no shutdown
exit

interface port-channel 1
switchport mode trunk
switchport trunk native vlan 99
no shutdown
exit

end
write memory
````



---


## DC1R5_SwitchB — Full Configuration Commands

````
enable
configure terminal
hostname DC1R5_SwitchB

interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk native vlan 99
channel-group 1 mode passive
no shutdown
exit

interface port-channel 1
switchport mode trunk
switchport trunk native vlan 99
no shutdown
exit

end
write memory
````





------------
