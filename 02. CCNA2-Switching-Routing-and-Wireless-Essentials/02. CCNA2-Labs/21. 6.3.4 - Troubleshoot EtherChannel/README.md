<h1 align="center"> 6.3.4 - Troubleshoot EtherChannel </h1>


---


### Lab Guide

[6.3.4 Packet Tracer - Troubleshoot EtherChannel.docx](https://github.com/user-attachments/files/35944371/6.3.4.Packet.Tracer.-.Troubleshoot.EtherChannel.docx)


---



### Background

A junior technician recently configured four switches. Users are complaining that the network is running slowly, and they would like we to investigate.



#### Port Channel Table

| Channel Group | Ports                              | Protocol    |
| ------------- | ---------------------------------- | ----------- |
| 1             | S1: G0/1, G0/2; S3: G0/1, G0/2     | LACP active |
| 2             | S2: G0/1, G0/2; S4: G0/1, G0/2     | LACP active |
| 3             | S1: F0/23, F0/24; S2: F0/23, F0/24 | LACP active |
| 4             | S3: F0/23, F0/24; S4: F0/23, F0/24 | LACP active |
| 5             | S1: F0/21, F0/22; S4: F0/21, F0/22 | LACP active |
| 6             | S2: F0/21, F0/22; S3: F0/21, F0/22 | LACP active |

#### **Device Interface Assignment Table**

| Device | Group | Ports        |
| ------ | ----- | ------------ |
| **S1** | 1     | G0/1, G0/2   |
|        | 3     | F0/23, F0/24 |
|        | 5     | F0/21, F0/22 |
| **S2** | 2     | G0/1, G0/2   |
|        | 3     | F0/23, F0/24 |
|        | 6     | F0/21, F0/22 |
| **S3** | 1     | G0/1, G0/2   |
|        | 4     | F0/23, F0/24 |
|        | 6     | F0/21, F0/22 |
| **S4** | 2     | G0/1, G0/2   |
|        | 4     | F0/23, F0/24 |
|        | 5     | F0/21, F0/22 |


#### Network Topology


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/00987d72-e67d-47e9-b8ee-a2d1e9a6f19c" />



----



## Walkthrough


<img width="1240" height="708" alt="image" src="https://github.com/user-attachments/assets/5e561192-c20c-49fb-9226-1df6446f2565" />




----



### Part 1: Examine the Physical Layer and Correct Switch Port Mode Issues


#### Step 1: Look for access ports.

##### On S1

Verify on each switch:
````
show interfaces status
````

<img width="723" height="477" alt="image" src="https://github.com/user-attachments/assets/18f05067-0246-4b90-9892-695dc6f4438c" />


##### On S2

Verify on each switch:
````
show interfaces status
````

<img width="715" height="485" alt="image" src="https://github.com/user-attachments/assets/5bf79dff-22ee-47ac-95eb-6195ab52ed44" />




##### On S3

Verify on each switch:
````
show interfaces status
````

<img width="707" height="485" alt="image" src="https://github.com/user-attachments/assets/e4ee6695-5c16-432c-b7f1-eeb8b44a0743" />



##### On S4

Verify on each switch:
````
show interfaces status
````

<img width="702" height="481" alt="image" src="https://github.com/user-attachments/assets/9fe82123-86ef-47d9-83fc-4852702f2e1a" />



##### Analyze all four switches
| Interface | S1    | S2     | S3    | S4    |
| --------- | ----- | ------ | ----- | ----- |
| Fa0/21    | Trunk | Access | Trunk | Trunk |
| Fa0/22    | Trunk | Access | Trunk | Trunk |
| Fa0/23    | Trunk | Access | Trunk | Trunk |
| Fa0/24    | Trunk | Access | Trunk | Trunk |
| Gi0/1     | Trunk | Access | Trunk | Trunk |
| Gi0/2     | Trunk | Access | Trunk | Trunk |


> **Problem identified**: All six participating physical interfaces on S2 are operating as access ports.



##### Analyze logical Port-channel interfaces

| Switch | Port-channel | Current Mode  | Status |
| ------ | ------------ | ------------- | ------ |
| S1     | Po1          | Trunk         | Down   |
| S1     | Po3          | Trunk         | Up     |
| S1     | Po5          | Trunk         | Up     |
| S2     | Po2          | Access VLAN 1 | Up     |
| S2     | Po3          | Access VLAN 1 | Up     |
| S2     | Po6          | Access VLAN 1 | Down   |
| S3     | Po1          | Trunk         | Down   |
| S3     | Po4          | Trunk         | Down   |
| S3     | Po6          | Trunk         | Down   |
| S4     | Po2          | Trunk         | Up     |
| S4     | Po4          | Trunk         | Up     |
| S4     | Po5          | Trunk         | Down   |



Now we can identify our current network topology:

<img width="174" height="150" alt="download" src="https://github.com/user-attachments/assets/20f2fa4d-57bd-47ee-aade-3a59881d9d45" />


----



#### Step 2: Verify ports are in trunk mode.

> The physical ports on **S1**, **S3** and **S4** are already operating as trunks.

On S2, configure Port-channel 2, Port-channel 3 and Port-channel 6 as static trunks.

````
S2# configure terminal

S2(config)# interface port-channel 2
S2(config-if)# switchport mode trunk
S2(config-if)# no shutdown
S2(config-if)# exit

S2(config)# interface port-channel 3
S2(config-if)# switchport mode trunk
S2(config-if)# no shutdown
S2(config-if)# exit

S2(config)# interface port-channel 6
S2(config-if)# switchport mode trunk
S2(config-if)# no shutdown
S2(config-if)# exit

S2(config)# end
````


Then verify:
````
S2# show interfaces status
````

**Output:**
````
Port      Name               Status       Vlan       Duplex  Speed Type
Po2                          connected    trunk      a-full  a-100 
Po3                          connected    trunk      a-full  a-100 
Po6                          notconnect   trunk      auto    auto  
Fa0/1                        notconnect   1          auto    auto  10/100BaseTX
Fa0/2                        notconnect   1          auto    auto  10/100BaseTX
Fa0/3                        notconnect   1          auto    auto  10/100BaseTX
Fa0/4                        notconnect   1          auto    auto  10/100BaseTX
Fa0/5                        notconnect   1          auto    auto  10/100BaseTX
Fa0/6                        notconnect   1          auto    auto  10/100BaseTX
Fa0/7                        notconnect   1          auto    auto  10/100BaseTX
Fa0/8                        notconnect   1          auto    auto  10/100BaseTX
Fa0/9                        notconnect   1          auto    auto  10/100BaseTX
Fa0/10                       notconnect   1          auto    auto  10/100BaseTX
Fa0/11                       notconnect   1          auto    auto  10/100BaseTX
Fa0/12                       notconnect   1          auto    auto  10/100BaseTX
Fa0/13                       notconnect   1          auto    auto  10/100BaseTX
Fa0/14                       notconnect   1          auto    auto  10/100BaseTX
Fa0/15                       notconnect   1          auto    auto  10/100BaseTX
Fa0/16                       notconnect   1          auto    auto  10/100BaseTX
Fa0/17                       notconnect   1          auto    auto  10/100BaseTX
Fa0/18                       notconnect   1          auto    auto  10/100BaseTX
Fa0/19                       notconnect   1          auto    auto  10/100BaseTX
Fa0/20                       notconnect   1          auto    auto  10/100BaseTX
Fa0/21                       connected    trunk      a-full  a-100 10/100BaseTX
Fa0/22                       connected    trunk      a-full  a-100 10/100BaseTX
Fa0/23                       connected    trunk      a-full  a-100 10/100BaseTX
Fa0/24                       connected    trunk      a-full  a-100 10/100BaseTX
Gig0/1                       connected    trunk      a-full  a-100 10/100/1000BaseTX
Gig0/2                       connected    trunk      a-full  a-100 10/100/1000BaseTX
````

Now it correct all.

---


Examine S1:
````
S1# show etherchannel summary
````

**Output:**
````
S1#show etherchannel summary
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

1      Po1(SD)           LACP   Gig0/1(I) Gig0/2(I) 
3      Po3(SU)           LACP   Fa0/23(P) Fa0/24(P) 
5      Po5(SU)           LACP   Fa0/21(P) Fa0/22(P)
````

> In this repeat all **Switch**, and we can identify:

| Switch | Channel | Protocol | Status     | Problem                    |
| ------ | ------- | -------- | ---------- | -------------------------- |
| S1     | Po1     | LACP     | Down       | Protocol mismatch with S3  |
| S1     | Po3     | LACP     | Up         | None observed              |
| S1     | Po5     | LACP     | Up locally | Incorrect assignment on S4 |
| S2     | Po2     | LACP     | Up         | None observed              |
| S2     | Po3     | LACP     | Up         | None observed              |
| S2     | Po6     | LACP     | Down       | Protocol mismatch with S3  |
| S3     | Po1     | PAgP     | Down       | Wrong protocol             |
| S3     | Po4     | PAgP     | Down       | Wrong protocol             |
| S3     | Po6     | PAgP     | Down       | Wrong protocol             |
| S4     | Po2     | LACP     | Up         | None observed              |
| S4     | Po4     | LACP     | Incorrect  | Wrong member interfaces    |
| S4     | Po5     | None     | Down       | Missing member interfaces  |


**Problems identified:**

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/930dec10-9c5a-4bfa-bfb4-6dff9f35a87d" />


| Problem                           | Switch | Required Correction                              |
| --------------------------------- | ------ | ------------------------------------------------ |
| Incorrect trunk mode              | S1, S2 | Already corrected                                |
| Incorrect port-channel assignment | S4     | Move Fa0/21–22 from group 4 to group 5           |
| Incorrect EtherChannel protocol   | S3     | Change PAgP to LACP Active on groups 1, 4, and 6 |

----



### Part 2: Identify and Correct Port Channel Assignment Issues


#### Step 1: Examine port channel assignments.

**Examine S1**

| Channel | Required Interfaces | Actual Interfaces | Assignment |
| ------- | ------------------- | ----------------- | ---------- |
| Po1     | Gi0/1–2             | Gi0/1–2           | Correct    |
| Po3     | Fa0/23–24           | Fa0/23–24         | Correct    |
| Po5     | Fa0/21–22           | Fa0/21–22         | Correct    |

**Examine S2**

| Channel | Required Interfaces | Actual Interfaces | Assignment |
| ------- | ------------------- | ----------------- | ---------- |
| Po2     | Gi0/1–2             | Gi0/1–2           | Correct    |
| Po3     | Fa0/23–24           | Fa0/23–24         | Correct    |
| Po6     | Fa0/21–22           | Fa0/21–22         | Correct    |

**Examine S3**

| Channel | Required Interfaces | Actual Interfaces | Assignment |
| ------- | ------------------- | ----------------- | ---------- |
| Po1     | Gi0/1–2             | Gi0/1–2           | Correct    |
| Po4     | Fa0/23–24           | Fa0/23–24         | Correct    |
| Po6     | Fa0/21–22           | Fa0/21–22         | Correct    |

> **Note:** S3 has correct channel assignments, but its negotiation protocol is incorrect. We will fix that in **Part 3: Identify and Correct Port Channel Protocol Issues**.


**Examine S4**:

| Channel | Required Interfaces | Actual Interfaces | Status    |
| ------- | ------------------- | ----------------- | --------- |
| Po2     | Gi0/1–2             | Gi0/1–2           | Correct   |
| Po4     | Fa0/23–24           | Fa0/21–24         | Incorrect |
| Po5     | Fa0/21–22           | None              | Incorrect |


> Fa0/21 and Fa0/22 are incorrectly assigned to Port-channel 4 instead of Port-channel 5.




----



#### Step 2: Correct port channel assignments.

The required correction on S4:


**Before correction:**

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/1a4171dc-4e09-4eb0-8e61-726f35781e48" />


**After correction:**

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/2293853f-66a8-4fa8-aca5-6edd98bd25da" />


---


##### Remove Fa0/21 and Fa0/22 from the incorrect channel group.
On **S4**:
````
S4# configure terminal
S4(config)# interface range fastEthernet 0/21 - 22
S4(config-if-range)# shutdown
S4(config-if-range)# no channel-group 4
S4(config-if-range)# exit
S4(config)# end
````

##### Assign Fa0/21 and Fa0/22 to channel group 5
````
S4# configure terminal
S4(config)# interface range fastEthernet 0/21 - 22
S4(config-if-range)# switchport mode trunk
S4(config-if-range)# channel-group 5 mode active
S4(config-if-range)# exit
````
````
S4(config)# interface port-channel 5
S4(config-if)# switchport mode trunk
S4(config-if)# no shutdown
S4(config-if)# exit
````
````
S4(config)# interface range fastEthernet 0/21 - 22
S4(config-if-range)# no shutdown
S4(config-if-range)# exit
````
````
S4(config)# end
S4# write memory
````


##### Verify the corrected channel assignments.
````
S4# show etherchannel summary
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

2      Po2(SU)           LACP   Gig0/1(P) Gig0/2(P) 
4      Po4(SD)           LACP   Fa0/23(I) Fa0/24(I) 
5      Po5(SU)           LACP   Fa0/21(P) Fa0/22(P)
````

> **Note**: Po4 may remain down because S3 is still configured with PAgP. This will be corrected in Part 3.



----


### Part 3: Identify and Correct Port Channel Protocol Issues


#### Step 1: Identify protocol issues.


##### Examine the protocols on all switches

| Switch | Po      | Current Protocol | Required Protocol | Status              |
| ------ | ------- | ---------------- | ----------------- | ------------------- |
| S1     | 1, 3, 5 | LACP             | LACP              | Correct             |
| S2     | 2, 3, 6 | LACP             | LACP              | Correct             |
| S3     | 1, 4, 6 | PAgP             | LACP              | Incorrect           |
| S4     | 2, 4    | LACP             | LACP              | Correct             |
| S4     | 5       | Previously empty | LACP              | Corrected in Part 2 |


##### Identify the incorrect protocol on S3.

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


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SD)           PAgP   Gig0/1(I) Gig0/2(I) 
4      Po4(SD)           PAgP   Fa0/23(I) Fa0/24(I) 
6      Po6(SD)           PAgP   Fa0/21(I) Fa0/22(I)
````


PAgP and LACP cannot negotiate an EtherChannel with each other:


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/2abf19ce-2c3e-436b-9056-458022168e36" />


---

#### Step 2: Correct Protocol issues.


##### Correct any switch ports that are not negotiating using LACP.
We must change all three EtherChannel groups on S3 from PAgP to LACP Active.

| Channel | Interfaces | Old Protocol | New Protocol |
| ------- | ---------- | ------------ | ------------ |
| Po1     | Gi0/1–2    | PAgP         | LACP Active  |
| Po4     | Fa0/23–24  | PAgP         | LACP Active  |
| Po6     | Fa0/21–22  | PAgP         | LACP Active  |


##### Shut down all affected physical interfaces on S3.
````
S3# configure terminal
````
````
S3(config)# interface range gigabitEthernet 0/1 - 2
S3(config-if-range)# shutdown
S3(config-if-range)# exit
````
````
S3(config)# interface range fastEthernet 0/21 - 24
S3(config-if-range)# shutdown
S3(config-if-range)# exit
````

````
S3(config)# end
````


##### Remove the existing PAgP channel memberships.
````
S3# configure terminal
````
````
S3(config)# interface range gigabitEthernet 0/1 - 2
S3(config-if-range)# no channel-group 1
S3(config-if-range)# exit
````
````
S3(config)# interface range fastEthernet 0/23 - 24
S3(config-if-range)# no channel-group 4
S3(config-if-range)# exit
````
````
S3(config)# interface range fastEthernet 0/21 - 22
S3(config-if-range)# no channel-group 6
S3(config-if-range)# exit
````
````
S3(config)# end
````


##### Remove the old logical Port-channel interfaces
After removing all physical memberships:
````
S3# configure terminal
S3(config)# no interface port-channel 1
S3(config)# no interface port-channel 4
S3(config)# no interface port-channel 6
S3(config)# end
````


##### Configure Port-channel 1 using LACP Active
````
S3# configure terminal
````
````
S3(config)# interface range gigabitEthernet 0/1 - 2
S3(config-if-range)# switchport mode trunk
S3(config-if-range)# channel-group 1 mode active
S3(config-if-range)# exit
````
````
S3(config)# interface port-channel 1
S3(config-if)# switchport mode trunk
S3(config-if)# no shutdown
S3(config-if)# exit
````
````
S3(config)# end
````




##### Configure Port-channel 4 using LACP Active

````
S3# configure terminal
````
````
S3(config)# interface range fastEthernet 0/23 - 24
S3(config-if-range)# switchport mode trunk
S3(config-if-range)# channel-group 4 mode active
S3(config-if-range)# exit
````
````
S3(config)# interface port-channel 4
S3(config-if)# switchport mode trunk
S3(config-if)# no shutdown
S3(config-if)# exit
````
````
S3(config)# end
````

##### Configure Port-channel 6 using LACP Active

````
S3# configure terminal
````
````
S3(config)# interface range fastEthernet 0/21 - 22
S3(config-if-range)# switchport mode trunk
S3(config-if-range)# channel-group 6 mode active
S3(config-if-range)# exit
````
````
S3(config)# interface port-channel 6
S3(config-if)# switchport mode trunk
S3(config-if)# no shutdown
S3(config-if)# exit
````
````
S3(config)# end
````



##### Enable all physical interfaces on S3.
````
S3# configure terminal
````
````
S3(config)# interface range gigabitEthernet 0/1 - 2
S3(config-if-range)# no shutdown
S3(config-if-range)# exit
````
````
S3(config)# interface range fastEthernet 0/21 - 24
S3(config-if-range)# no shutdown
S3(config-if-range)# exit
````
````
S3(config)# end
S3# write memory
````



##### Verify the corrected configuration on S3.
````
S3# show etherchannel summary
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

1      Po1(SU)           LACP   Gig0/1(P) Gig0/2(P) 
4      Po4(SU)           LACP   Fa0/23(P) Fa0/24(P) 
6      Po6(SU)           LACP   Fa0/21(P) Fa0/22(P)
````


Now it **Up** all.


----



#### Now we completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/4d7a0fb5-dabb-4e56-a3ad-0664a815b9a4" />



Now we got full score.




------------------


### Summary Configuration Command:

#### S1 - Full Configuration
````
enable
configure terminal
hostname S1
no ip domain-lookup

spanning-tree mode pvst
spanning-tree vlan 1 priority 4096

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 1 mode active
exit

interface port-channel 1
description LACP_TO_S3
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 3 mode active
exit

interface port-channel 3
description LACP_TO_S2
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 5 mode active
exit

interface port-channel 5
description LACP_TO_S4
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````




#### S2 - Full Configuration
````
enable
configure terminal
hostname S2
no ip domain-lookup

spanning-tree mode pvst

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 2 mode active
exit

interface port-channel 2
description LACP_TO_S4
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 3 mode active
exit

interface port-channel 3
description LACP_TO_S1
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 6 mode active
exit

interface port-channel 6
description LACP_TO_S3
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````



#### S3 - Full Configuration
````
enable
configure terminal
hostname S3
no ip domain-lookup

spanning-tree mode pvst

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 1 mode active
exit

interface port-channel 1
description LACP_TO_S1
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 4 mode active
exit

interface port-channel 4
description LACP_TO_S4
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 6 mode active
exit

interface port-channel 6
description LACP_TO_S2
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````



#### S4 - Full Configuration
````
enable
configure terminal
hostname S4
no ip domain-lookup

spanning-tree mode pvst

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 2 mode active
exit

interface port-channel 2
description LACP_TO_S2
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 4 mode active
exit

interface port-channel 4
description LACP_TO_S3
switchport mode trunk
no shutdown
exit

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 5 mode active
exit

interface port-channel 5
description LACP_TO_S1
switchport mode trunk
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````




#### Enable All Physical Interfaces
After completing the configurations on all four switches, execute these commands on S1, S2, S3 and S4.
````
configure terminal

interface range fastEthernet 0/21 - 24
no shutdown
exit

interface range gigabitEthernet 0/1 - 2
no shutdown
exit

end
write memory
````







----------------------
