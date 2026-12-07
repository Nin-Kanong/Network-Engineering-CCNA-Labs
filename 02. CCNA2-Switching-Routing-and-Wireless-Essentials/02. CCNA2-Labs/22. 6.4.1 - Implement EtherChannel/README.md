<h1 align="center"> 6.4.1 - Implement EtherChannel </h1> 


---


### Lab Guide

[6.4.1 Packet Tracer - Implement Etherchannel.docx](https://github.com/user-attachments/files/35970192/6.4.1.Packet.Tracer.-.Implement.Etherchannel.docx)



---


### Background
We have been assigned the task of designing an EtherChannel implementation for a company that wants to improve the performance of their switch trunk links. We will try several different ways of implementing the EtherChannel links in order to evaluate which is the best for the company. You will build the topology, configure trunk ports, and implement LACP and PAgP EtherChannels.


----


## Walkthrough


### Part 1: Build the network.


#### Step 1: Obtain the devices that are required.



**Network Topology:**

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/f573888c-9c4c-4444-93af-31fbbfdfff13" />


**Port Channel Table**:

| Port-channel | Devices   | Interfaces on Both Ends | Protocol |
| ------------ | --------- | ----------------------- | -------- |
| 1            | SWA ↔ SWB | Gi0/1, Gi0/2            | PAgP     |
| 2            | SWA ↔ SWC | Fa0/21, Fa0/22          | LACP     |
| 3            | SWB ↔ SWC | Fa0/23, Fa0/24          | LACP     |

**Device Configuration Table**:

| Device | Group | Interfaces | Mode      |
| ------ | ----- | ---------- | --------- |
| SWA    | 1     | Gi0/1–2    | Desirable |
| SWA    | 2     | Fa0/21–22  | Active    |
| SWB    | 1     | Gi0/1–2    | Desirable |
| SWB    | 3     | Fa0/23–24  | Passive   |
| SWC    | 2     | Fa0/21–22  | Active    |
| SWC    | 3     | Fa0/23–24  | Active    |



**Prepare the required equipment**

| Device         | Model or Type           | Quantity |
| -------------- | ----------------------- | -------- |
| Switch         | Cisco 2960-24TT         | 3        |
| Ethernet cable | Copper Straight-Through | 6        |


**Connect the devices:**

| Source | Interface | Destination | Interface | Port-channel |
| ------ | --------- | ----------- | --------- | ------------ |
| SWA    | `Gi0/1`   | SWB         | `Gi0/1`   | `Po1`        |
| SWA    | `Gi0/2`   | SWB         | `Gi0/2`   | `Po1`        |
| SWA    | `Fa0/21`  | SWC         | `Fa0/21`  | `Po2`        |
| SWA    | `Fa0/22`  | SWC         | `Fa0/22`  | `Po2`        |
| SWB    | `Fa0/23`  | SWC         | `Fa0/23`  | `Po3`        |
| SWB    | `Fa0/24`  | SWC         | `Fa0/24`  | `Po3`        |


<img width="1047" height="657" alt="image" src="https://github.com/user-attachments/assets/4befa7b9-43ac-4573-b201-dadadbf27f16" />


Now we completed to build it.


----



#### Step 2: Name the devices.

##### Change the device display names.

Click the text label below each switch and rename it according to the following table.

| Default Display Name | New Display Name |
| -------------------- | ---------------- |
| Switch0              | SWA              |
| Switch1              | SWB              |
| Switch2              | SWC              |

##### Configure the CLI hostnames.


**On SWA:**
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SWA
SWA(config)# no ip domain-lookup
SWA(config)# end
````

**On SWB:**
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SWB
SWB(config)# no ip domain-lookup
SWB(config)# end
````


**On SWC:**
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SWC
SWC(config)# no ip domain-lookup
SWC(config)# end
````

----



### Part 2: Configure EtherChannel


Before configuring EtherChannel, the activity requires all participating physical interfaces to be configured as static trunks.

##### Configure SWA trunk ports.

````
SWA# configure terminal
````
````
SWA(config)# interface range gigabitEthernet 0/1 - 2
SWA(config-if-range)# switchport mode trunk
SWA(config-if-range)# no shutdown
SWA(config-if-range)# exit
````
````
SWA(config)# interface range fastEthernet 0/21 - 22
SWA(config-if-range)# switchport mode trunk
SWA(config-if-range)# no shutdown
SWA(config-if-range)# exit
````
````
SWA(config)# end
````

Then verify:
````
show interfaces trunk
````
**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/21      on           802.1q         trunking      1
Fa0/22      on           802.1q         trunking      1
Gig0/1      on           802.1q         trunking      1
Gig0/2      on           802.1q         trunking      1
````


##### Configure SWB trunk ports.
````
SWB# configure terminal
````
````
SWB(config)# interface range gigabitEthernet 0/1 - 2
SWB(config-if-range)# switchport mode trunk
SWB(config-if-range)# no shutdown
SWB(config-if-range)# exit
````
````
SWB(config)# interface range fastEthernet 0/23 - 24
SWB(config-if-range)# switchport mode trunk
SWB(config-if-range)# no shutdown
SWB(config-if-range)# exit
````
````
SWB(config)# end
````


Then verify:
````
show interfaces trunk
````
**Output**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/23      on           802.1q         trunking      1
Fa0/24      on           802.1q         trunking      1
Gig0/1      on           802.1q         trunking      1
Gig0/2      on           802.1q         trunking      1
````




##### Configure SWC trunk ports.
````
SWC# configure terminal
````
````
SWC(config)# interface range fastEthernet 0/21 - 24
SWC(config-if-range)# switchport mode trunk
SWC(config-if-range)# no shutdown
SWC(config-if-range)# exit
````
````
SWC(config)# end
````


Then verify:
````
show interfaces trunk
````
**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/21      on           802.1q         trunking      1
Fa0/22      on           802.1q         trunking      1
Fa0/23      on           802.1q         trunking      1
Fa0/24      on           802.1q         trunking      1
````


----


#### Step 1: Configure a PAgP EtherChannel.

Configure Port-channel 1 between SWA and SWB. Both switches must actively negotiate the PAgP EtherChannel using Desirable mode.


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/ccf339c1-078e-4e1d-9621-40184f091361" />


| Setting                    | Value                     |
| -------------------------- | ------------------------- |
| Devices                    | SWA and SWB               |
| Physical interfaces        | Gi0/1, Gi0/2              |
| Channel group              | 1                         |
| Protocol                   | PAgP                      |
| SWA mode                   | Desirable                 |
| SWB mode                   | Desirable                 |
| Switchport mode            | Trunk                     |
| Maximum aggregate capacity | 2 Gbps at 1 Gbps per link |



##### Shut down the physical interfaces on both switches.
**On SWA:**
````
SWA# configure terminal
SWA(config)# interface range gigabitEthernet 0/1 - 2
SWA(config-if-range)# shutdown
SWA(config-if-range)# end
````



**On SWB:**
````
SWB# configure terminal
SWB(config)# interface range gigabitEthernet 0/1 - 2
SWB(config-if-range)# shutdown
SWB(config-if-range)# end
````

---


##### Configure PAgP on SWA
````
SWA# configure terminal
````
````
SWA(config)# interface range gigabitEthernet 0/1 - 2
SWA(config-if-range)# channel-group 1 mode desirable
SWA(config-if-range)# exit
````
````
SWA(config)# interface port-channel 1
SWA(config-if)# switchport mode trunk
SWA(config-if)# no shutdown
SWA(config-if)# exit
````
````
SWA(config)# end
````


##### Configure PAgP on SWB.
````
SWB# configure terminal
````
````
SWB(config)# interface range gigabitEthernet 0/1 - 2
SWB(config-if-range)# channel-group 1 mode desirable
SWB(config-if-range)# exit
````
````
SWB(config)# interface port-channel 1
SWB(config-if)# switchport mode trunk
SWB(config-if)# no shutdown
SWB(config-if)# exit
````

````
SWB(config)# end
````


##### Enable the physical interfaces.

**On SWA:**
````
SWA# configure terminal
SWA(config)# interface range gigabitEthernet 0/1 - 2
SWA(config-if-range)# no shutdown
SWA(config-if-range)# end
SWA# write memory
````

**On SWB:**
````
SWB# configure terminal
SWB(config)# interface range gigabitEthernet 0/1 - 2
SWB(config-if-range)# no shutdown
SWB(config-if-range)# end
SWB# write memory
````


##### Verify Port-channel 1.
**On SWA:**
````
SWA# show etherchannel summary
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


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SD)           PAgP   Gig0/1(I) Gig0/2(I) 
````




**On SWB:**
````
SWB# show etherchannel summary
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


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Gig0/1(P) Gig0/2(P) 
````





---------


#### Step 2: Configure a LACP EtherChannel

Configure Port-channel 2 between SWA and SWC. Both switches must actively negotiate using LACP Active mode.


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/e937574b-1d11-443e-b2ba-000fc8586934" />


| Setting                    | Value          |
| -------------------------- | -------------- |
| Devices                    | SWA and SWC    |
| Physical interfaces        | Fa0/21, Fa0/22 |
| Channel group              | 2              |
| Protocol                   | LACP           |
| SWA mode                   | Active         |
| SWC mode                   | Active         |
| Switchport mode            | Trunk          |
| Maximum aggregate capacity | 200 Mbps       |



----



##### Shut down the physical interfaces.

**On SWA:**
````
SWA# configure terminal
SWA(config)# interface range fastEthernet 0/21 - 22
SWA(config-if-range)# shutdown
SWA(config-if-range)# end
````




**On SWC:**
````
SWC# configure terminal
SWC(config)# interface range fastEthernet 0/21 - 22
SWC(config-if-range)# shutdown
SWC(config-if-range)# end
````




##### Configure LACP on SWA
````
SWA# configure terminal
````
````
SWA(config)# interface range fastEthernet 0/21 - 22
SWA(config-if-range)# channel-group 2 mode active
SWA(config-if-range)# exit
````
````
SWA(config)# interface port-channel 2
SWA(config-if)# switchport mode trunk
SWA(config-if)# no shutdown
SWA(config-if)# exit
````
````
SWA(config)# end
````



##### Configure LACP on SWC
````
SWC# configure terminal
````
````
SWC(config)# interface range fastEthernet 0/21 - 22
SWC(config-if-range)# channel-group 2 mode active
SWC(config-if-range)# exit
````
````
SWC(config)# interface port-channel 2
SWC(config-if)# switchport mode trunk
SWC(config-if)# no shutdown
SWC(config-if)# exit
````
````
SWC(config)# end
````




##### Enable the physical interfaces.
**On SWA:**
````
SWA# configure terminal
SWA(config)# interface range fastEthernet 0/21 - 22
SWA(config-if-range)# no shutdown
SWA(config-if-range)# end
SWA# write memory
````

**On SWC:**
````
SWC# configure terminal
SWC(config)# interface range fastEthernet 0/21 - 22
SWC(config-if-range)# no shutdown
SWC(config-if-range)# end
SWC# write memory
````




##### Verify Port-channel 2.
**On SWA:**
````
SWA# show etherchannel summary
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

1      Po1(SU)           PAgP   Gig0/1(P) Gig0/2(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P) 
````



**On SWC:**
````
SWC# show etherchannel summary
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


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
````



------



#### Step 3: Configure a Backup LACP EtherChannel
Configure Port-channel 3 between SWB and SWC

In this step, SWC initiates negotiation, while SWB only responds.

Therefore:
- **SWB:** LACP Passive
- **SWC:** LACP Active


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/6e9e4aeb-15e7-45e4-90bd-b902190c1155" />



| Setting                    | Value          |
| -------------------------- | -------------- |
| Devices                    | SWB and SWC    |
| Physical interfaces        | Fa0/23, Fa0/24 |
| Channel group              | 3              |
| Protocol                   | LACP           |
| SWB mode                   | Passive        |
| SWC mode                   | Active         |
| Switchport mode            | Trunk          |
| Maximum aggregate capacity | 200 Mbps       |



##### Shut down physical interfaces.

**On SWB:**
````
SWB# configure terminal
SWB(config)# interface range fastEthernet 0/23 - 24
SWB(config-if-range)# shutdown
SWB(config-if-range)# end
````


**On SWC:**
````
SWC# configure terminal
SWC(config)# interface range fastEthernet 0/23 - 24
SWC(config-if-range)# shutdown
SWC(config-if-range)# end
````




##### Configure LACP Passive on SWB.

````
SWB# configure terminal
````
````
SWB(config)# interface range fastEthernet 0/23 - 24
SWB(config-if-range)# channel-group 3 mode passive
SWB(config-if-range)# exit
````
````
SWB(config)# interface port-channel 3
SWB(config-if)# switchport mode trunk
SWB(config-if)# no shutdown
SWB(config-if)# exit
````
````
SWB(config)# end
````



##### Configure LACP Active on SWC.
````
SWC# configure terminal
````
````
SWC(config)# interface range fastEthernet 0/23 - 24
SWC(config-if-range)# channel-group 3 mode active
SWC(config-if-range)# exit
````
````
SWC(config)# interface port-channel 3
SWC(config-if)# switchport mode trunk
SWC(config-if)# no shutdown
SWC(config-if)# exit
````
````
SWC(config)# end
````




##### Enable the physical interfaces.

**On SWB:**
````
SWB# configure terminal
SWB(config)# interface range fastEthernet 0/23 - 24
SWB(config-if-range)# no shutdown
SWB(config-if-range)# end
SWB# write memory
````

**On SWC:**
````
SWC# configure terminal
SWC(config)# interface range fastEthernet 0/23 - 24
SWC(config-if-range)# no shutdown
SWC(config-if-range)# end
SWC# write memory
````



After configure all now we see it working all:


<img width="1103" height="622" alt="image" src="https://github.com/user-attachments/assets/2eb3d647-f89e-4d69-8a12-7e822cbb9279" />


---



##### Verify Port-channel 3 
**On SWB:**
````
SWB# show etherchannel summary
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


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Gig0/1(P) Gig0/2(P) 
2      Po2(SD)           LACP   Fa0/21(D) Fa0/22(D) 
3      Po3(SU)           LACP   Fa0/23(P) Fa0/24(P)
````


**On SWC:**
````
SWC# show etherchannel summary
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

2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P) 
3      Po3(SU)           LACP   Fa0/23(P) Fa0/24(P)
````



Now we completed all.

------------------



#### Now we got successful to completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/373be679-108d-4879-b116-d9a183ca3627" />



Now we got full score.



------


### Summary Configuration Commands:


#### SWA - Full Configuration
````
enable
configure terminal
hostname SWA
no ip domain-lookup

spanning-tree mode pvst

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 1 mode desirable
exit

interface port-channel 1
description PAGP_TO_SWB
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 2 mode active
exit

interface port-channel 2
description LACP_TO_SWC
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
````




#### SWB - Full Configuration

````
enable
configure terminal
hostname SWB
no ip domain-lookup

spanning-tree mode pvst

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 1 mode desirable
exit

interface port-channel 1
description PAGP_TO_SWA
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 3 mode passive
exit

interface port-channel 3
description BACKUP_LACP_TO_SWC
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
````



#### SWC - Full Configuration

````
enable
configure terminal
hostname SWC
no ip domain-lookup

spanning-tree mode pvst

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 2 mode active
exit

interface port-channel 2
description LACP_TO_SWA
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 3 mode active
exit

interface port-channel 3
description BACKUP_LACP_TO_SWB
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
````



----


#### Enable all physical interfaces.
After completing the configurations on all three switches, execute the following commands.


##### On SWA
````
configure terminal

interface range gigabitEthernet 0/1 - 2
no shutdown
exit

interface range fastEthernet 0/21 - 22
no shutdown
exit

end
write memory
````


##### On SWB
````
configure terminal

interface range gigabitEthernet 0/1 - 2
no shutdown
exit

interface range fastEthernet 0/23 - 24
no shutdown
exit

end
write memory
````


##### On SWC
````
configure terminal

interface range fastEthernet 0/21 - 24
no shutdown
exit

end
write memory
````



----


#### Verification commands.

````
terminal length 0
show etherchannel summary
show interfaces status
show interfaces trunk
show spanning-tree
show spanning-tree active
show cdp neighbors
show running-config
write memory
````



-------------------------------------------
