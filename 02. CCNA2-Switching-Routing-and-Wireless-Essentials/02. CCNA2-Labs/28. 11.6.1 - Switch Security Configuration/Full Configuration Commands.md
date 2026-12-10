<h1 align="center"> Full Configuration Commands </h1>


---


## SW-1 - Full Configuration

````
enable
configure terminal
hostname SW-1

vlan 100
 name Native
 exit

vlan 999
 name BlackHole
 exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 100
 ip dhcp snooping trust
 no shutdown
 exit

interface range fastEthernet 0/3 - 9, fastEthernet 0/11 - 23
 switchport mode access
 switchport access vlan 999
 shutdown
 exit

interface range fastEthernet 0/1 - 2, fastEthernet 0/10, fastEthernet 0/24
 switchport mode access
 switchport port-security
 switchport port-security maximum 4
 switchport port-security violation restrict
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
 exit

interface fastEthernet 0/1
 switchport port-security mac-address 0010.11E8.3CBB
 exit

interface range fastEthernet 0/1 - 2, fastEthernet 0/10, fastEthernet 0/24
 switchport port-security mac-address sticky
 exit

interface range fastEthernet 0/1 - 24
 ip dhcp snooping limit rate 5
 exit

end
write memory
````

----



## SW-2 - Full Configuration

````
enable
configure terminal
hostname SW-2

vlan 100
 name Native
 exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 100
 no shutdown
 exit

ip dhcp snooping
ip dhcp snooping vlan 10,20,99

spanning-tree portfast default

end
write memory
````



---


## SW-1 - Verification Commands
````
show vlan brief
show interfaces status
show interfaces trunk
show interfaces g0/1 switchport
show interfaces g0/2 switchport
show port-security
show port-security address
show port-security interface f0/1
show port-security interface f0/2
show port-security interface f0/10
show port-security interface f0/24
show ip dhcp snooping
show ip dhcp snooping binding
show spanning-tree summary
show running-config
````

---



## SW-2 - Verification Commands
````
show vlan brief
show interfaces status
show interfaces trunk
show interfaces g0/1 switchport
show interfaces g0/2 switchport
show ip dhcp snooping
show ip dhcp snooping binding
show spanning-tree summary
show running-config
````


-----





## **Command Explanation**

| Command                                               | Description                                                                                                        |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `vlan 100`                                            | Creates the dedicated native VLAN.                                                                                 |
| `name Native`                                         | Assigns the name Native to VLAN 100.                                                                               |
| `vlan 999`                                            | Creates the BlackHole VLAN for unused ports.                                                                       |
| `name BlackHole`                                      | Assigns the name BlackHole to VLAN 999.                                                                            |
| `switchport mode trunk`                               | Configures the interface as a static trunk port.                                                                   |
| `switchport nonegotiate`                              | Disables Dynamic Trunking Protocol (DTP) negotiation.                                                              |
| `switchport trunk native vlan 100`                    | Sets VLAN 100 as the native VLAN on the trunk port.                                                                |
| `switchport mode access`                              | Configures the interface as a static access port.                                                                  |
| `switchport access vlan 999`                          | Assigns unused switch ports to VLAN 999.                                                                           |
| `shutdown`                                            | Administratively disables an interface.                                                                            |
| `no shutdown`                                         | Administratively enables an interface.                                                                             |
| `switchport port-security`                            | Enables port security on the interface.                                                                            |
| `switchport port-security maximum 4`                  | Allows a maximum of four secure MAC addresses per port.                                                            |
| `switchport port-security violation restrict`         | Drops unauthorized traffic, increments violation counters, and generates notifications without disabling the port. |
| `switchport port-security mac-address 0010.11E8.3CBB` | Manually configures an authorized secure MAC address on the interface.                                             |
| `switchport port-security mac-address sticky`         | Automatically learns secure MAC addresses and adds them to the running configuration.                              |
| `ip dhcp snooping trust`                              | Configures an interface as trusted, allowing DHCP server messages through the port.                                |
| `ip dhcp snooping limit rate 5`                       | Limits incoming DHCP messages to five packets per second.                                                          |
| `ip dhcp snooping`                                    | Enables DHCP Snooping globally on the switch.                                                                      |
| `ip dhcp snooping vlan 10,20,99`                      | Enables DHCP Snooping on VLANs 10, 20, and 99.                                                                     |
| `spanning-tree portfast`                              | Allows an access port to enter the STP forwarding state immediately.                                               |
| `spanning-tree bpduguard enable`                      | Places a protected interface into an err-disabled state when a BPDU is received.                                   |
| `spanning-tree portfast default`                      | Enables PortFast by default on all nontrunking ports.                                                              |
| `write memory`                                        | Saves the running configuration to the startup configuration.                                                      |




------------
