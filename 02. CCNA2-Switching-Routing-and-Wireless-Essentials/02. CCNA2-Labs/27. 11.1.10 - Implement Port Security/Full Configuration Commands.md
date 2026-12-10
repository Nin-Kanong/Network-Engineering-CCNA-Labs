<h1 align="center"> Full Configuration Commands </h1>




----



## S1 - Full Configuration
````
enable
configure terminal
hostname S1
no ip domain-lookup

interface vlan 1
ip address 10.10.10.2 255.255.255.0
no shutdown
exit

interface range fastEthernet 0/1 - 2
switchport mode access
switchport access vlan 1
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
no shutdown
exit

interface range fastEthernet 0/3 - 24, gigabitEthernet 0/1 - 2
shutdown
exit

end
write memory
````


----



## Configuration Commands for Original PKA Activity

If the basic switch configuration and IP addresses are already configured, we only need these commands.

````
enable
configure terminal

interface range fastEthernet 0/1 - 2
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
exit

interface range fastEthernet 0/3 - 24, gigabitEthernet 0/1 - 2
shutdown
exit

end
write memory
````


----



## Complete Verification Commands
````
terminal length 0
show interfaces status
show port-security
show port-security address
show port-security interface fastEthernet 0/1
show port-security interface fastEthernet 0/2
show mac address-table
show running-config
````




---------





## **Command Explanation**

| Command                                       | Description                                                                                   |
| --------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `switchport mode access`                      | Configures the interface as a static access port.                                             |
| `switchport port-security`                    | Enables port security on the interface.                                                       |
| `switchport port-security maximum 1`          | Allows only one secure MAC address per port.                                                  |
| `switchport port-security mac-address sticky` | Automatically learns secure MAC addresses and adds them to the running configuration.         |
| `switchport port-security violation restrict` | Drops unauthorized traffic and records security violations without disabling the port.        |
| `interface range`                             | Selects multiple interfaces simultaneously for configuration.                                 |
| `shutdown`                                    | Administratively disables an interface.                                                       |
| `no shutdown`                                 | Administratively enables an interface.                                                        |
| `show port-security`                          | Displays the port security configuration summary.                                             |
| `show port-security address`                  | Displays secure MAC addresses learned or configured on switch ports.                          |
| `show port-security interface f0/2`           | Displays detailed port security information, security status, and violation counts for Fa0/2. |
| `show interfaces status`                      | Displays interface status, VLAN, speed, and duplex information.                               |
| `show run \| begin interface`                | Displays the running configuration starting from the interface section.                       |
| `show mac address-table`                      | Displays learned MAC addresses and their associated switch ports.                             |
| `write memory`                                | Saves the running configuration to the startup configuration.                                 |



-----------
