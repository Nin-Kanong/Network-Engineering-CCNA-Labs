<h1 align="center"> Configure Cisco VLAN + VTP + STP + EtherChannel </h1>



---


### Technologies

Here is the information from the image formatted as a Markdown table:

| Technology | Full Name | Description |
| :--- | :--- | :--- |
| **VLAN** | Virtual Local Area Network | Separates one physical network into multiple logical networks, such as IT, HR and Finance. |
| **VTP** | VLAN Trunking Protocol | Automatically distributes VLAN database information from a VTP server to client switches. |
| **STP** | Spanning Tree Protocol | Prevents Layer 2 network loops and activates redundant paths when primary connections fail. |
| **EtherChannel** | Link Aggregation | Combines multiple physical interfaces into one logical connection to increase aggregate bandwidth and provide link redundancy. |


---


### Network Topology

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/eaee2432-c957-4248-b51b-d2d64d65ccf4" />



---




## Part 1: Setup Devices:


<img width="986" height="645" alt="image" src="https://github.com/user-attachments/assets/eff98656-a3f7-4537-8be7-be42bf8fc5d0" />


| Category | Quantity | Details | Names / Type |
| :--- | :--- | :--- | :--- |
| **Switches** | 3 | Cisco 2960-24TT<br>*(Network Devices → Switches → 2960)* | SW1, SW2, SW3 |
| **PCs** | 6 | PC-PT<br>*(End Devices → PC)* | PC1, PC2, PC3, PC4, PC5, PC6 |
| **Cables** | 12 | 6 Copper Cross-Over cables<br>6 Copper Straight-Through cables | *(Can also use automatic connection)* |


### Connect all network devices

#### Switch-to-switch connections

Use Copper Cross-Over cables:
| Source | Port | Destination | Port | EtherChannel |
| :--- | :--- | :--- | :--- | :--- |
| **SW1** | Fa0/1 | SW2 | Fa0/1 | Po1 |
| **SW1** | Fa0/2 | SW2 | Fa0/2 | Po1 |
| **SW1** | Fa0/3 | SW3 | Fa0/1 | Po2 |
| **SW1** | Fa0/4 | SW3 | Fa0/2 | Po2 |
| **SW2** | Fa0/3 | SW3 | Fa0/3 | Po3 |
| **SW2** | Fa0/4 | SW3 | Fa0/4 | Po3 |


#### Switch-to-PC connections

Use Copper Straight-Through cables:
| Switch | Interface | Computer | Interface | VLAN |
| :--- | :--- | :--- | :--- | :--- |
| **SW2** | Fa0/5 | PC1 | Fa0 | 10 |
| **SW2** | Fa0/6 | PC2 | Fa0 | 20 |
| **SW2** | Fa0/7 | PC3 | Fa0 | 30 |
| **SW3** | Fa0/5 | PC4 | Fa0 | 10 |
| **SW3** | Fa0/6 | PC5 | Fa0 | 20 |
| **SW3** | Fa0/7 | PC6 | Fa0 | 30 |


---


### Network addressing plan

<img width="1640" height="700" alt="image" src="https://github.com/user-attachments/assets/781c4166-3a70-4758-a839-c842c1649c26" />


#### VLAN information

| VLAN ID | VLAN name | Network | Subnet mask |
| :--- | :--- | :--- | :--- |
| **10** | IT | 192.168.10.0/24 | 255.255.255.0 |
| **20** | HR | 192.168.20.0/24 | 255.255.255.0 |
| **30** | FINANCE | 192.168.30.0/24 | 255.255.255.0 |


#### IP address configuration

| Device | IP address | Subnet mask | VLAN |
| :--- | :--- | :--- | :--- |
| **PC1** | 192.168.10.10 | 255.255.255.0 | 10 |
| **PC2** | 192.168.20.10 | 255.255.255.0 | 20 |
| **PC3** | 192.168.30.10 | 255.255.255.0 | 30 |
| **PC4** | 192.168.10.20 | 255.255.255.0 | 10 |
| **PC5** | 192.168.20.20 | 255.255.255.0 | 20 |
| **PC6** | 192.168.30.20 | 255.255.255.0 | 30 |


In this Go to **PC** → **Desktop** → **IP Configuration** → **Static**:

<img width="997" height="692" alt="image" src="https://github.com/user-attachments/assets/72c6f0e7-98a1-47a1-b1e4-78cbc14c2d97" />



Then in this repeat it all **PC**.


---


## Part 2: Basic switch configuration

### Configure SW1

Open **SW1** → **CLI**, then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# end
SW1# write memory
````



### Configure SW2

````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup
SW2(config)# end
SW2# write memory
````



### Configure SW3
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW3
SW3(config)# no ip domain-lookup
SW3(config)# end
SW3# write memory
````



Explain command:

| Command | Description |
| :--- | :--- |
| ``enable`` | Enters privileged EXEC mode |
| ``configure terminal`` | Enters global configuration mode |
| ``hostname`` | Changes the device name |
| ``no ip domain-lookup`` | Prevents unwanted DNS lookups |
| ``end`` | Returns to privileged EXEC mode |
| ``write memory`` | Saves the configuration |


----




## Part 3: VTP configuration

### VTP architecture


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/df139673-15f0-4cfc-b2a7-50f0005719b7" />


| Switch | VTP mode | Domain | Version |
| :--- | :--- | :--- | :--- |
| **SW1** | Server | ENTERPRISE | 2 |
| **SW2** | Client | ENTERPRISE | 2 |
| **SW3** | Client | ENTERPRISE | 2 |

VTP password: 
````
Network123
````


---


### Configure VTP Server on SW1

````
SW1# configure terminal
SW1(config)# vtp domain ENTERPRISE
SW1(config)# vtp password Network123
SW1(config)# vtp version 2
SW1(config)# vtp mode server
SW1(config)# end
SW1# write memory
````



Then verify:
````
SW1# show vtp status
````


**Output:**
````
VTP Version capable             : 1 to 2
VTP version running             : 2
VTP Domain Name                 : ENTERPRISE
VTP Pruning Mode                : Disabled
VTP Traps Generation            : Disabled
Device ID                       : 00E0.8FD5.B700
Configuration last modified by 0.0.0.0 at 3-1-93 01:00:06
Local updater ID is 0.0.0.0 (no valid interface found)

Feature VLAN : 
--------------
VTP Operating Mode                : Server
Maximum VLANs supported locally   : 255
Number of existing VLANs          : 5
Configuration Revision            : 1
MD5 digest                        : 0xD4 0x5C 0x75 0x21 0x1B 0x34 0x92 0x27 
                                    0x81 0xC6 0x4A 0x58 0x02 0x2A 0xFE 0x0F
````

Now we see:

| Switch | VTP mode | Domain | Version |
| :--- | :--- | :--- | :--- |
| **SW1** | Server | ENTERPRISE | 2 |
| **SW2** | Client | ENTERPRISE | 2 |
| **SW3** | Client | ENTERPRISE | 2 |




### Configure VTP Client on SW2

````
SW2# configure terminal
SW2(config)# vtp domain ENTERPRISE
SW2(config)# vtp password Network123
SW2(config)# vtp version 2
SW2(config)# vtp mode client
SW2(config)# end
SW2# write memory
````


### Configure VTP Client on SW3
````
SW3# configure terminal
SW3(config)# vtp domain ENTERPRISE
SW3(config)# vtp password Network123
SW3(config)# vtp version 2
SW3(config)# vtp mode client
SW3(config)# end
SW3# write memory
````



Explain command:

| Command | Description |
| :--- | :--- |
| **`vtp domain ENTERPRISE`** | Creates or joins the VTP domain |
| **`vtp password Network123`** | Configures the VTP password |
| **`vtp version 2`** | Enables VTP version 2 |
| **`vtp mode server`** | Allows centralized VLAN administration |
| **`vtp mode client`** | Learns VLAN database information |
| **`show vtp status`** | Displays VTP configuration |
| **`show vtp password`** | Verifies VTP password |
| **`show vtp counters`** | Displays VTP advertisement statistics |


-----



## Part 4: Trunk configuration

### Configure trunk ports on all switches

In this Trunk ports carry traffic for multiple VLANs between switches:

<img width="1024" height="450" alt="download" src="https://github.com/user-attachments/assets/07ecbac6-a912-4dc5-af60-5fb2ea772837" />


#### On SW1
````
SW1# configure terminal
SW1(config)# interface range fastEthernet 0/1 - 4
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
SW1(config)# end
````

Then verify:
````
Verify trunk configuration
````
**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/1       on           802.1q         trunking      1
Fa0/2       on           802.1q         trunking      1
Fa0/3       on           802.1q         trunking      1
Fa0/4       on           802.1q         trunking      1

Port        Vlans allowed on trunk
Fa0/1       1-1005
Fa0/2       1-1005
Fa0/3       1-1005
Fa0/4       1-1005

Port        Vlans allowed and active in management domain
Fa0/1       1
Fa0/2       1
Fa0/3       1
Fa0/4       1

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/1       1
Fa0/2       1
Fa0/3       1
Fa0/4       1
````



#### On SW2
````
SW2# configure terminal
SW2(config)# interface range fastEthernet 0/1 - 4
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit
SW2(config)# end
````


Then verify:
````
Verify trunk configuration
````

**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/1       on           802.1q         trunking      1
Fa0/2       on           802.1q         trunking      1
Fa0/3       on           802.1q         trunking      1
Fa0/4       on           802.1q         trunking      1

Port        Vlans allowed on trunk
Fa0/1       1-1005
Fa0/2       1-1005
Fa0/3       1-1005
Fa0/4       1-1005

Port        Vlans allowed and active in management domain
Fa0/1       1
Fa0/2       1
Fa0/3       1
Fa0/4       1

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/1       1
Fa0/2       none
Fa0/3       none
Fa0/4       none
````


#### On SW3

````
SW3# configure terminal
SW3(config)# interface range fastEthernet 0/1 - 4
SW3(config-if-range)# switchport mode trunk
SW3(config-if-range)# no shutdown
SW3(config-if-range)# exit
SW3(config)# end
````

Then verify:
````
Verify trunk configuration
````

**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/1       on           802.1q         trunking      1
Fa0/2       on           802.1q         trunking      1
Fa0/3       on           802.1q         trunking      1
Fa0/4       on           802.1q         trunking      1

Port        Vlans allowed on trunk
Fa0/1       1-1005
Fa0/2       1-1005
Fa0/3       1-1005
Fa0/4       1-1005

Port        Vlans allowed and active in management domain
Fa0/1       1
Fa0/2       1
Fa0/3       1
Fa0/4       1

Port        Vlans in spanning tree forwarding state and not pruned
Fa0/1       1
Fa0/2       none
Fa0/3       1
Fa0/4       1
````


> **Note**: Some ports may be blocked by STP, but they can still be configured as trunks.



---




## Part 5: VLAN Configuration


### Create all VLANs on SW1

In this **SW1** is our VTP Server, we only need to create **VLANs** on **SW1**.

Then enter:
````
SW1# configure terminal
````

**Create VLAN 10:**
````
SW1(config)# vlan 10
SW1(config-vlan)# name IT
SW1(config-vlan)# exit
````

**Create VLAN 20:**
````
SW1(config)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# exit
````

**Create VLAN 30:**
````
SW1(config)# vlan 30
SW1(config-vlan)# name FINANCE
SW1(config-vlan)# exit
````

Finish:

````
SW1(config)# end
SW1# write memory
````




Then in this verify it:
````
how vlan brief
````

**Output:**
````
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
10   IT                               active    
20   HR                               active    
30   FINANCE                          active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
````


In this we can verify all switch.


----


### Assign VLANs to access ports on SW2

In this click on **SW2** -> **CLI**, then enter:

````
SW2# configure terminal
SW2(config)# interface fastEthernet 0/5
SW2(config-if)# description PC1-IT
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10
SW2(config-if)# spanning-tree portfast
SW2(config-if)# spanning-tree bpduguard enable
SW2(config-if)# no shutdown
SW2(config-if)# exit
````

````
SW2(config)# interface fastEthernet 0/6
SW2(config-if)# description PC2-HR
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# spanning-tree portfast
SW2(config-if)# spanning-tree bpduguard enable
SW2(config-if)# no shutdown
SW2(config-if)# exit
````


````
SW2(config)# interface fastEthernet 0/7
SW2(config-if)# description PC3-FINANCE
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 30
SW2(config-if)# spanning-tree portfast
SW2(config-if)# spanning-tree bpduguard enable
SW2(config-if)# no shutdown
SW2(config-if)# exit
````

````
SW2(config)# end
SW2# write memory
````


Then verify it:
````
show vlan brief
````
**Output:**
````
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/8, Fa0/9, Fa0/10, Fa0/11
                                                Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20, Fa0/21, Fa0/22, Fa0/23
                                                Fa0/24, Gig0/1, Gig0/2
10   IT                               active    Fa0/5
20   HR                               active    Fa0/6
30   FINANCE                          active    Fa0/7
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
````

---


### Assign VLANs to access ports on SW3

Click on **SW3** -> **CLI**, then enter:
````
SW3# configure terminal
SW3(config)# interface fastEthernet 0/5
SW3(config-if)# description PC4-IT
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 10
SW3(config-if)# spanning-tree portfast
SW3(config-if)# spanning-tree bpduguard enable
SW3(config-if)# no shutdown
SW3(config-if)# exit
````

````
SW3(config)# interface fastEthernet 0/6
SW3(config-if)# description PC5-HR
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 20
SW3(config-if)# spanning-tree portfast
SW3(config-if)# spanning-tree bpduguard enable
SW3(config-if)# no shutdown
SW3(config-if)# exit
````

````
SW3(config)# interface fastEthernet 0/7
SW3(config-if)# description PC6-FINANCE
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 30
SW3(config-if)# spanning-tree portfast
SW3(config-if)# spanning-tree bpduguard enable
SW3(config-if)# no shutdown
SW3(config-if)# exit
````

````
SW3(config)# end
SW3# write memory
````


Then verify it:
````
show vlan brief
````
**Output:**
````
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/8, Fa0/9, Fa0/10, Fa0/11
                                                Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20, Fa0/21, Fa0/22, Fa0/23
                                                Fa0/24, Gig0/1, Gig0/2
10   IT                               active    Fa0/5
20   HR                               active    Fa0/6
30   FINANCE                          active    Fa0/7
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
````


Command explain:

| Command | Description |
| :--- | :--- |
| **`vlan 10`** | Creates VLAN 10 |
| **`name IT`** | Assigns a VLAN name |
| **`switchport mode access`** | Configures an access port |
| **`switchport access vlan 10`** | Assigns the port to VLAN 10 |
| **`switchport mode trunk`** | Carries multiple VLANs |
| **`spanning-tree portfast`** | Allows an end-device port to enter forwarding quickly |
| **`spanning-tree bpduguard enable`** | Protects an end-device port against unexpected BPDUs |
| **`description`** | Documents the connected device |

----




## Part 6: EtherChannel configuration

### EtherChannel protocols

| Protocol | Mode | Description |
| :--- | :--- | :--- |
| **LACP** | Active | Initiates negotiation |
| **LACP** | Passive | Responds to negotiation |
| **PAgP** | Desirable | Initiates negotiation |
| **PAgP** | Auto | Responds to negotiation |
| **Static** | On | Creates channel without negotiation |


#### Compatible modes

| Switch A | Switch B | Result |
| :--- | :--- | :--- |
| **Active** | Active | Works |
| **Active** | Passive | Works |
| **Passive** | Passive | Fails |
| **Desirable** | Desirable | Works |
| **Desirable** | Auto | Works |
| **Auto** | Auto | Fails |
| **On** | On | Works |
| **Active** | Desirable | Fails |

In this we will use LACP Active–Active on all EtherChannel connections because LACP is an industry-standard protocol and Active–Active is straightforward to configure.

---



### EtherChannel design

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/0cfb0108-0b50-4922-999c-0ea91266d283" />


| Group | Connection | Aggregate capacity |
| :--- | :--- | :--- |
| **Po1** | SW1 ↔ SW2 | 200 Mbps |
| **Po2** | SW1 ↔ SW3 | 200 Mbps |
| **Po3** | SW2 ↔ SW3 | 200 Mbps |

> EtherChannel increases aggregate bandwidth across multiple traffic flows. A single flow is normally limited to one physical member link.




### Configure EtherChannel on SW1

In this open our **SW1** -> **CLI**:


#### Port-channel 1 - SW1 to SW2

````
SW1# configure terminal
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
````

````
SW1(config)# interface port-channel 1
SW1(config-if)# description LACP-TO-SW2
SW1(config-if)# switchport mode trunk
SW1(config-if)# no shutdown
SW1(config-if)# exit
````

#### Port-channel 2 - SW1 to SW3

````
SW1(config)# interface range fastEthernet 0/3 - 4
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# channel-group 2 mode active
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
````

````
SW1(config)# interface port-channel 2
SW1(config-if)# description LACP-TO-SW3
SW1(config-if)# switchport mode trunk
SW1(config-if)# no shutdown
SW1(config-if)# exit
````

````
SW1(config)# end
SW1# write memory
````


Verify:
````
show etherchannel summary
````
**Output:**
````
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P) 
2      Po2(SU)           LACP   Fa0/3(P) Fa0/4(P)
````


---


### Configure EtherChannel on SW2

In this click on **SW2** -> **CLI**.

#### Port-channel 1 - SW2 to SW1

````
SW2# configure terminal
SW2(config)# interface range fastEthernet 0/1 - 2
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# channel-group 1 mode active
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit

SW2(config)# interface port-channel 1
SW2(config-if)# description LACP-TO-SW1
SW2(config-if)# switchport mode trunk
SW2(config-if)# no shutdown
SW2(config-if)# exit
````


#### Port-channel 3 - SW2 to SW3
````
SW2(config)# interface range fastEthernet 0/3 - 4
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# channel-group 3 mode active
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit
````

````
SW2(config)# interface port-channel 3
SW2(config-if)# description LACP-TO-SW3
SW2(config-if)# switchport mode trunk
SW2(config-if)# no shutdown
SW2(config-if)# exit
````

````
SW2(config)# end
SW2# write memory
````


Then verify:
````
show etherchannel summary
````
**Output:**
````
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P) 
3      Po3(SU)           LACP   Fa0/3(P) Fa0/4(P)
````


---



### Configure EtherChannel on SW3

In this click on **SW3* -> **CLI**.

#### Port-channel 2 - SW3 to SW1

````
SW3# configure terminal
SW3(config)# interface range fastEthernet 0/1 - 2
SW3(config-if-range)# switchport mode trunk
SW3(config-if-range)# channel-group 2 mode active
SW3(config-if-range)# no shutdown
SW3(config-if-range)# exit
````

````
SW3(config)# interface port-channel 2
SW3(config-if)# description LACP-TO-SW1
SW3(config-if)# switchport mode trunk
SW3(config-if)# no shutdown
SW3(config-if)# exit
````





#### Port-channel 3 - SW3 to SW2

````
SW3(config)# interface range fastEthernet 0/3 - 4
SW3(config-if-range)# switchport mode trunk
SW3(config-if-range)# channel-group 3 mode active
SW3(config-if-range)# no shutdown
SW3(config-if-range)# exit
````

````
SW3(config)# interface port-channel 3
SW3(config-if)# description LACP-TO-SW2
SW3(config-if)# switchport mode trunk
SW3(config-if)# no shutdown
SW3(config-if)# exit
````

````
SW3(config)# end
SW3# write memory
````



> **Note**: During configuration, temporary channel or STP warnings may appear until both ends are configured correctly.




Afterconfig all then verify it:
````
show etherchannel summary
````

**Output:**
````
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P) 
2      Po2(SU)           LACP   Fa0/3(P) Fa0/4(P)
````


In this verify all switch.



##### EtherChannel flags
| Flag | Meaning |
| :--- | :--- |
| **S** | Layer 2 EtherChannel |
| **U** | Port-channel in use |
| **P** | Physical port successfully bundled |
| **D** | Down |
| **I** | Standalone |
| **s** | Suspended |

**EtherChannel verification commands:**

| Command | Description |
| :--- | :--- |
| **`show etherchannel summary`** | Displays EtherChannel status |
| **`show etherchannel detail`** | Displays detailed channel information |
| **`show etherchannel port-channel`** | Displays logical channel details |
| **`show interfaces port-channel 1`** | Displays Po1 interface information |
| **`show lacp neighbor`** | Displays LACP neighbors |
| **`show etherchannel load-balance`** | Displays load-balancing method |



----



## Part 7: Spanning Tree Protocol configuration


### Design STP Root Bridge election

We will configure **SW1** as the primary Root Bridge and **SW2** as the secondary Root Bridge.

<img width="300" height="137" alt="download" src="https://github.com/user-attachments/assets/98404e43-3649-4178-ae5a-f355080ec978" />



### Configure Rapid PVST+ on SW1

````
SW1# configure terminal
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# spanning-tree vlan 1 priority 4096
SW1(config)# spanning-tree vlan 10 priority 4096
SW1(config)# spanning-tree vlan 20 priority 4096
SW1(config)# spanning-tree vlan 30 priority 4096
SW1(config)# end
SW1# write memory
````


Then verify:
````
SW1# show spanning-tree vlan 10
````

**Output:**
````
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0060.3E0B.8E23
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    4106  (priority 4096 sys-id-ext 10)
             Address     0060.3E0B.8E23
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Po1              Desg FWD 12        128.27   P2p
Po2              Desg FWD 12        128.28   P2p
````


### Configure Rapid PVST+ on SW2
````
SW2# configure terminal
SW2(config)# spanning-tree mode rapid-pvst
SW2(config)# spanning-tree vlan 1 priority 8192
SW2(config)# spanning-tree vlan 10 priority 8192
SW2(config)# spanning-tree vlan 20 priority 8192
SW2(config)# spanning-tree vlan 30 priority 8192
SW2(config)# end
SW2# write memory
````

Then verify:
````
SW2# show spanning-tree vlan 10
````
**Output:**
````
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0060.3E0B.8E23
             Cost        12
             Port        27(Port-channel1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    8202  (priority 8192 sys-id-ext 10)
             Address     00D0.D376.70E2
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/5            Desg BLK 19        128.5    P2p
Po1              Root LIS 12        128.27   P2p
Po3              Desg FWD 12        128.28   P2p
````


### Configure Rapid PVST+ on SW3
````
SW3# configure terminal
SW3(config)# spanning-tree mode rapid-pvst
SW3(config)# spanning-tree vlan 1 priority 32768
SW3(config)# spanning-tree vlan 10 priority 32768
SW3(config)# spanning-tree vlan 20 priority 32768
SW3(config)# spanning-tree vlan 30 priority 32768
SW3(config)# end
SW3# write memory
````

Verify:
````
SW3# show spanning-tree vlan 10
````
**Output:**
````
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0060.3E0B.8E23
             Cost        12
             Port        27(Port-channel2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0060.70EA.7371
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/5            Desg BLK 19        128.5    P2p
Po2              Root LIS 12        128.27   P2p
Po3              Altn BLK 12        128.28   P2p
````

---


### The final STP topology

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/9e1a64eb-b722-4bd2-99eb-9ad5d73ced79" />


| Role | Description |
| :--- | :--- |
| **RP** | Root Port |
| **DP** | Designated Port |
| **AP** | Alternate Port |


> EtherChannel Po3 is operational, but STP blocks forwarding at the SW3 end for these VLANs to prevent a network loop. This is not an EtherChannel failure.


---



### Part 8: Network connectivity testing

#### Test computers in the same VLAN 

Go to **PC1** → **Desktop** → **Command Prompt**.

##### Test VLAN 10 - IT

From PC1:
````cmd
ping 192.168.10.20
````
**Output:**
````
Pinging 192.168.10.20 with 32 bytes of data:

Reply from 192.168.10.20: bytes=32 time<1ms TTL=128
Reply from 192.168.10.20: bytes=32 time<1ms TTL=128
Reply from 192.168.10.20: bytes=32 time=27ms TTL=128
Reply from 192.168.10.20: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.10.20:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 27ms, Average = 6ms
````



##### Test VLAN 20 - HR
From PC2:
````cmd
ping 192.168.20.20
````
**Output:**
````
Pinging 192.168.20.20 with 32 bytes of data:

Reply from 192.168.20.20: bytes=32 time<1ms TTL=128
Reply from 192.168.20.20: bytes=32 time<1ms TTL=128
Reply from 192.168.20.20: bytes=32 time<1ms TTL=128
Reply from 192.168.20.20: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.20.20:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
````


##### Test VLAN 30 - Finance
From PC3:
````cmd
ping 192.168.30.20
````

**Output:**
````
Pinging 192.168.30.20 with 32 bytes of data:

Reply from 192.168.30.20: bytes=32 time<1ms TTL=128
Reply from 192.168.30.20: bytes=32 time<1ms TTL=128
Reply from 192.168.30.20: bytes=32 time=1ms TTL=128
Reply from 192.168.30.20: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.30.20:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
````



---


## Part 9: EtherChannel and STP failover testing

### Test automatic network redundancy

Use this interactive diagram to understand what happens when physical connections fail.

#### Normal

<img width="189" height="150" alt="download" src="https://github.com/user-attachments/assets/83c0e34c-264e-461f-b479-443f38f2f08c" />


| Metric | Value |
| :--- | :--- |
| **Po1 aggregate capacity** | 200 Mbps |
| **Connectivity after convergence** | Reachable |
| **Active traffic path** | PC1 → SW2 → SW1 → SW3 → PC4 |
| **Additional Info** | Both members are active. STP prevents loops using the alternate path. |

#### One Link Fails

<img width="189" height="150" alt="download" src="https://github.com/user-attachments/assets/1993043f-77a1-4ba2-8a06-3b45a4361cd3" />


| Metric | Value |
| :--- | :--- |
| **Po1 aggregate capacity** | 100 Mbps |
| **Connectivity after convergence** | Reachable |
| **Active traffic path** | PC1 → SW2 → SW1 → SW3 → PC4 |
| **Additional Info** | EtherChannel remains operational using its surviving physical member. |

#### Pol Fails

<img width="189" height="150" alt="download" src="https://github.com/user-attachments/assets/203a6909-9668-4a73-b28a-37ed2b989192" />


| Metric | Value |
| :--- | :--- |
| **Po1 aggregate capacity** | 0 Mbps |
| **Connectivity after convergence** | Reachable |
| **Active traffic path** | PC1 → SW2 → SW3 → PC4 |
| **Additional Info** | STP activates the alternate Port-channel 3 path after reconvergence. |


---



### Test 1 - Shut down one EtherChannel member

Start continuous ping on **PC1**:

````cmd
ping -t 192.168.10.20
````
**Output:**
````
Pinging 192.168.10.20 with 32 bytes of data:

Reply from 192.168.10.20: bytes=32 time=1ms TTL=128
Reply from 192.168.10.20: bytes=32 time<1ms TTL=128
Reply from 192.168.10.20: bytes=32 time=1ms TTL=128
Reply from 192.168.10.20: bytes=32 time=2ms TTL=128
Reply from 192.168.10.20: bytes=32 time<1ms TTL=128
Reply from 192.168.10.20: bytes=32 time=1ms TTL=128
````


On **SW1** -> **CLI**, shut down ``Fa0/1``:

````
SW1# configure terminal
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# shutdown
SW1(config-if)# end
````


Then verify:
````
SW1# show etherchannel summary
````

**Output:**
````
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P) 
2      Po2(SU)           LACP   Fa0/3(P) Fa0/4(P)
````

> In this network should remain operational because Fa0/2 is still available.


#### Restore Fa0/1
````
SW1# configure terminal
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# no shutdown
SW1(config-if)# end
````



### Test 2 - Shut down the entire EtherChannel

Now shut down both physical interfaces belonging to **Po1**.

````
SW1# configure terminal
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# shutdown
SW1(config-if-range)# end
````

Verify EtherChannel status:
````
SW1# show etherchannel summary
````

**Output:**
````
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P) 
2      Po2(SU)           LACP   Fa0/3(P) Fa0/4(P)
````


##### Then verify STP on SW2:
````
SW2# show spanning-tree vlan 10
````
**Output:**
````
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0060.3E0B.8E23
             Cost        12
             Port        27(Port-channel1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    8202  (priority 8192 sys-id-ext 10)
             Address     00D0.D376.70E2
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/5            Desg FWD 19        128.5    P2p
Po1              Root FWD 12        128.27   P2p
Po3              Desg FWD 12        128.28   P2p
````


##### Verify STP on SW3:
````
SW3# show spanning-tree vlan 10
````

**Output:**
````
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0060.3E0B.8E23
             Cost        12
             Port        27(Port-channel2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0060.70EA.7371
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/5            Desg FWD 19        128.5    P2p
Po2              Root FWD 12        128.27   P2p
Po3              Altn BLK 12        128.28   P2p
````



Then restore the primary EtherChannel
````
SW1# configure terminal
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# no shutdown
SW1(config-if-range)# end
````



Now we completed all.


---



#### Now we completed VLAN + VTP + STP + EtherChannel:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/ea9a0ce8-3f29-43e8-bb9a-c893dcde143d" />





----------
