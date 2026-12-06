<h1 align="center"> 6.2.4 - Configure EtherChannel </h1>



---


### Lab Guide

[6.2.4 Packet Tracer - Configure EtherChannel.docx](https://github.com/user-attachments/files/35942570/6.2.4.Packet.Tracer.-.Configure.EtherChannel.docx)



---


### Port Channel Table

| Channel Group | Ports                              | Protocol        |
| ------------- | ---------------------------------- | --------------- |
| 1             | S1: F0/21, F0/22; S3: F0/21, F0/22 | PAgP            |
| 2             | S1: G0/1, G0/2; S2: G0/1, G0/2     | LACP            |
| 3             | S2: F0/23, F0/24; S3: F0/23, F0/24 | Negotiated LACP |


---


### Objectives
- **Part 1**: Configure Basic Switch Settings
- **Part 2**: Configure an EtherChannel with Cisco PAgP
- **Part 3**: Configure an 802.3ad LACP EtherChannel
- **Part 4**: Configure a Redundant EtherChannel Link


---


## Walkthrough

<img width="1125" height="576" alt="image" src="https://github.com/user-attachments/assets/05d65d90-e5db-444e-95fe-11d996b17874" />



### Part 1: Configure Basic Switch Settings

#### Configure S1
Open **S1** → **CLI**, enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# no ip domain-lookup
S1(config)# line console 0
S1(config-line)# logging synchronous
S1(config-line)# exit
S1(config)# end
````


#### Configure S2
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname S2
S2(config)# no ip domain-lookup
S2(config)# line console 0
S2(config-line)# logging synchronous
S2(config-line)# exit
S2(config)# end
````

#### Configure S3
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname S3
S3(config)# no ip domain-lookup
S3(config)# line console 0
S3(config-line)# logging synchronous
S3(config-line)# exit
S3(config)# end
````


##### Command explanation

| Command               | Description                                                |
| --------------------- | ---------------------------------------------------------- |
| `enable`              | Enters privileged EXEC mode.                               |
| `configure terminal`  | Enters global configuration mode.                          |
| `hostname`            | Configures the switch name.                                |
| `no ip domain-lookup` | Disables unwanted DNS lookups.                             |
| `line console 0`      | Enters console configuration mode.                         |
| `logging synchronous` | Prevents console messages from interrupting command entry. |
| `end`                 | Returns to privileged EXEC mode.                           |



#### Verify existing interface configurations

##### On S1
````
S1# show interfaces | include Ethernet
S1# show interfaces status
S1# show interfaces trunk
````

<img width="706" height="866" alt="image" src="https://github.com/user-attachments/assets/4d5f9f52-43e6-4146-96d3-74388c7787ad" />


##### On S2
````
S2# show interfaces | include Ethernet
S2# show interfaces status
S2# show interfaces trunk
````

##### On S3
````
S3# show interfaces | include Ethernet
S3# show interfaces status
S3# show interfaces trunk
````




---


#### Configure all required interfaces as static trunks


##### Configure trunk interfaces on S1
````
S1# configure terminal
S1(config)# interface range fastEthernet 0/21 - 22
S1(config-if-range)# switchport mode trunk
S1(config-if-range)# no shutdown
S1(config-if-range)# exit
````
````
S1(config)# interface range gigabitEthernet 0/1 - 2
S1(config-if-range)# switchport mode trunk
S1(config-if-range)# no shutdown
S1(config-if-range)# exit
````
````
S1(config)# end
S1# write memory
````




##### Configure trunk interfaces on S2
````
S2# configure terminal
S2(config)# interface range gigabitEthernet 0/1 - 2
S2(config-if-range)# switchport mode trunk
S2(config-if-range)# no shutdown
S2(config-if-range)# exit
````
````
S2(config)# interface range fastEthernet 0/23 - 24
S2(config-if-range)# switchport mode trunk
S2(config-if-range)# no shutdown
S2(config-if-range)# exit
````
````
S2(config)# end
S2# write memory
````


##### Configure trunk interfaces on S3

````
S3# configure terminal
S3(config)# interface range fastEthernet 0/21 - 22
S3(config-if-range)# switchport mode trunk
S3(config-if-range)# no shutdown
S3(config-if-range)# exit
````
````
S3(config)# interface range fastEthernet 0/23 - 24
S3(config-if-range)# switchport mode trunk
S3(config-if-range)# no shutdown
S3(config-if-range)# exit
````

````
S3(config)# end
S3# write memory
````


---



#### Verify:

##### show interfaces trunk

**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      auto         n-802.1q       trunking      1
Gig0/2      auto         n-802.1q       trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005
Gig0/2      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1
Gig0/2      1

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      none
Gig0/2      none
````


> In this repeat it all three switches.




-----------------



### Part 2: Configure an EtherChannel with Cisco PAgP

In this part, we will configure Port-channel 1 between **S1** and **S3** using PAgP.


#### Step 1: Configure Port Channel 1


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/088a42f5-4478-4810-b783-711d4ba0e15a" />


| Setting            | Value     |
| ------------------ | --------- |
| Source switch      | S1        |
| Destination switch | S3        |
| Interfaces         | Fa0/21–22 |
| Channel group      | 1         |
| Protocol           | PAgP      |
| S1 mode            | Desirable |
| S3 mode            | Desirable |
| Interface mode     | Trunk     |

---


##### Verify existing trunk interfaces

**On S1:**

````
S1# show interfaces trunk
````

**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/21      auto         n-802.1q       trunking      1
Fa0/22      auto         n-802.1q       trunking      1
Gig0/1      auto         n-802.1q       trunking      1
Gig0/2      auto         n-802.1q       trunking      1
````



**On S3:**
````
S3# show interfaces trunk
````
**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Fa0/21      on           802.1q         trunking      1
Fa0/22      on           802.1q         trunking      1
Fa0/23      on           802.1q         trunking      1
Fa0/24      on           802.1q         trunking      1
````

> Ensure that ``Fa0/21`` and ``Fa0/22`` are trunks with native VLAN 1.


##### Shut down physical interfaces on S1
````
S1# configure terminal
S1(config)# interface range fastEthernet 0/21 - 22
S1(config-if-range)# shutdown
S1(config-if-range)# end
````


##### Shut down physical interfaces on S3
````
S3# configure terminal
S3(config)# interface range fastEthernet 0/21 - 22
S3(config-if-range)# shutdown
S3(config-if-range)# end
````



Now after we shutdown all then back to our **Switch 1** and **Switch 3** is down:


<img width="1048" height="581" alt="image" src="https://github.com/user-attachments/assets/108bdc12-e046-4f1c-8161-d3fbe1bb50a5" />


> In this we shut down both sides before configuring EtherChannel to reduce the risk of an EtherChannel misconfiguration.


##### Configure PAgP on S1
````
S1# configure terminal
S1(config)# interface range fastEthernet 0/21 - 22
S1(config-if-range)# channel-group 1 mode desirable
S1(config-if-range)# exit
````
````
S1(config)# interface port-channel 1
S1(config-if)# switchport mode trunk
S1(config-if)# exit
````
````
S1(config)# end
````


##### Configure PAgP on S3
````
S3# configure terminal
S3(config)# interface range fastEthernet 0/21 - 22
S3(config-if-range)# channel-group 1 mode desirable
S3(config-if-range)# exit
````
````
S3(config)# interface port-channel 1
S3(config-if)# switchport mode trunk
S3(config-if)# exit
````
````
S3(config)# end
````



##### Enable EtherChannel interfaces on S1
````
S1# configure terminal
S1(config)# interface port-channel 1
S1(config-if)# no shutdown
S1(config-if)# exit
````
````
S1(config)# interface range fastEthernet 0/21 - 22
S1(config-if-range)# no shutdown
S1(config-if-range)# end
S1# write memory
````


##### Enable EtherChannel interfaces on S3
````
S3# configure terminal
S3(config)# interface port-channel 1
S3(config-if)# no shutdown
S3(config-if)# exit
````
````
S3(config)# interface range fastEthernet 0/21 - 22
S3(config-if-range)# no shutdown
S3(config-if-range)# end
S3# write memory
````



After configure **S1** and **S3** now we see it up again:

<img width="997" height="582" alt="image" src="https://github.com/user-attachments/assets/967d6631-1032-414b-b514-a0be207b1bf2" />


----



#### Step 2: Verify Port Channel 1 status

##### Verify S1
````
S1# show etherchannel summary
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

1      Po1(SU)           PAgP   Fa0/21(P) Fa0/22(P)
````



##### Verify S3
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


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
````



##### Verify trunk interfaces
On S1 and S3:
````
show interfaces trunk
````

**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Po1         on           802.1q         trunking      1
Gig0/1      auto         n-802.1q       trunking      1
Gig0/2      auto         n-802.1q       trunking      1
````

> Then repeat it on **S3**.


##### Verify STP
````
show spanning-tree
````
**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.436E.8494
             Cost        12
             Port        27(Port-channel1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     000A.F313.2395
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi0/1            Desg FWD 4         128.25   P2p
Gi0/2            Desg FWD 4         128.26   P2p
Po1              Root FWD 12        128.27   P2p
````



##### Verify logical interface status
````
show interfaces port-channel 1
````
<img width="710" height="427" alt="image" src="https://github.com/user-attachments/assets/81215da5-d223-4218-a5ae-f4097a01da47" />


Mow we see it **Up**.

--------------------



### Part 3: Configure an 802.3ad LACP EtherChannel

In this we will configure Port-channel 2 between S1 and S2 using LACP.


#### Step 1: Configure Port Channel 2

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/85738f47-31ab-487f-b08d-94707cd67787" />


| Setting            | Value   |
| ------------------ | ------- |
| Source switch      | S1      |
| Destination switch | S2      |
| Interfaces         | Gi0/1–2 |
| Channel group      | 2       |
| Protocol           | LACP    |
| S1 mode            | Active  |
| S2 mode            | Active  |
| Interface mode     | Trunk   |

---



##### Shut down physical interfaces on S1
````
S1# configure terminal
S1(config)# interface range gigabitEthernet 0/1 - 2
S1(config-if-range)# shutdown
S1(config-if-range)# end
````

##### Shut down physical interfaces on S2
````
S2# configure terminal
S2(config)# interface range gigabitEthernet 0/1 - 2
S2(config-if-range)# shutdown
S2(config-if-range)# end
````

##### Configure LACP on S1
````
S1# configure terminal
S1(config)# interface range gigabitEthernet 0/1 - 2
S1(config-if-range)# channel-group 2 mode active
S1(config-if-range)# exit
````
````
S1(config)# interface port-channel 2
S1(config-if)# switchport mode trunk
S1(config-if)# exit
````
````
S1(config)# end
````


##### Configure LACP on S2
````
S2# configure terminal
S2(config)# interface range gigabitEthernet 0/1 - 2
S2(config-if-range)# channel-group 2 mode active
S2(config-if-range)# exit
````
````
S2(config)# interface port-channel 2
S2(config-if)# switchport mode trunk
S2(config-if)# exit
````
````
S2(config)# end
````


##### Enable EtherChannel interfaces on S1
````
S1# configure terminal
S1(config)# interface port-channel 2
S1(config-if)# no shutdown
S1(config-if)# exit
````
````
S1(config)# interface range gigabitEthernet 0/1 - 2
S1(config-if-range)# no shutdown
S1(config-if-range)# end
S1# write memory
````


##### Enable EtherChannel interfaces on S2
````
S2# configure terminal
S2(config)# interface port-channel 2
S2(config-if)# no shutdown
S2(config-if)# exit
````
````
S2(config)# interface range gigabitEthernet 0/1 - 2
S2(config-if-range)# no shutdown
S2(config-if-range)# end
S2# write memory
````



---


#### Step 2: Verify Port Channel 2 status

##### Verify S1
````
S1# show etherchannel summary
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

1      Po1(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
2      Po2(SU)           LACP   Gig0/1(P) Gig0/2(P)
````



##### Verify S2
````
S2# show etherchannel summary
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

2      Po2(SU)           LACP   Gig0/1(P) Gig0/2(P)
````


##### Verify trunk status
On S1 and S2:
````
show interfaces trunk
````

**Output:**
````
Port        Mode         Encapsulation  Status        Native vlan
Po1         on           802.1q         trunking      1
Po2         on           802.1q         trunking      1
````

Then repeat it in **S2**.


##### Verify Port-channel 2
````
show interfaces port-channel 2
````

<img width="632" height="426" alt="image" src="https://github.com/user-attachments/assets/fb81bdff-872b-48de-a46e-9623a51f4a6c" />


Nwo we see it **Up**.



##### Verify spanning tree
````
show spanning-tree
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.436E.8494
             Cost        12
             Port        27(Port-channel1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     000A.F313.2395
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Po2              Desg FWD 3         128.28   P2p
Po1              Root FWD 12        128.27   P2p
````

-----------


### Part 4: Configure a Redundant EtherChannel Link


In this we will configure Port-channel 3 between S2 and S3 using LACP Passive and Active modes.


#### Step 1: Configure Port Channel 3

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/d8043f3a-e500-4947-9e14-33a987e15fd1" />


| Setting            | Value     |
| ------------------ | --------- |
| Source switch      | S2        |
| Destination switch | S3        |
| Interfaces         | Fa0/23–24 |
| Channel group      | 3         |
| Protocol           | LACP      |
| S2 mode            | Passive   |
| S3 mode            | Active    |
| Interface mode     | Trunk     |

----


##### Check available EtherChannel modes
On **S2**:
````
S2# configure terminal
S2(config)# interface range fastEthernet 0/23 - 24
S2(config-if-range)# channel-group 3 mode ?
````



##### Shut down physical interfaces on S2
````
S2# configure terminal
S2(config)# interface range fastEthernet 0/23 - 24
S2(config-if-range)# shutdown
S2(config-if-range)# end
````

##### Shut down physical interfaces on S3
````
S3# configure terminal
S3(config)# interface range fastEthernet 0/23 - 24
S3(config-if-range)# shutdown
S3(config-if-range)# end
````


##### Configure LACP Passive on S2
````
S2# configure terminal
S2(config)# interface range fastEthernet 0/23 - 24
S2(config-if-range)# channel-group 3 mode passive
S2(config-if-range)# exit
````
````
S2(config)# interface port-channel 3
S2(config-if)# switchport mode trunk
S2(config-if)# exit
````
````
S2(config)# end
````

##### Configure LACP Active on S3
````
S3# configure terminal
S3(config)# interface range fastEthernet 0/23 - 24
S3(config-if-range)# channel-group 3 mode active
S3(config-if-range)# exit
````

````
S3(config)# interface port-channel 3
S3(config-if)# switchport mode trunk
S3(config-if)# exit
````
````
S3(config)# end
````


##### Enable EtherChannel interfaces on S2
````
S2# configure terminal
S2(config)# interface port-channel 3
S2(config-if)# no shutdown
S2(config-if)# exit
````
````
S2(config)# interface range fastEthernet 0/23 - 24
S2(config-if-range)# no shutdown
S2(config-if-range)# end
S2# write memory
````

##### Enable EtherChannel interfaces on S3
````
S3# configure terminal
S3(config)# interface port-channel 3
S3(config-if)# no shutdown
S3(config-if)# exit
````
````
S3(config)# interface range fastEthernet 0/23 - 24
S3(config-if-range)# no shutdown
S3(config-if-range)# end
S3# write memory
````


Now after we completed to configure **S2** and **S3**, now we see it **UP**:


<img width="990" height="570" alt="image" src="https://github.com/user-attachments/assets/765b7cef-e5e8-4fb9-8c5c-1a04c1f314f8" />


----




#### Step 2: Verify Port Channel 3 status


##### Verify S2
````
S2# show etherchannel summary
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

2      Po2(SU)           LACP   Gig0/1(P) Gig0/2(P) 
3      Po3(SU)           LACP   Fa0/23(P) Fa0/24(P) 
````





##### Verify S3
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

1      Po1(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
2      Po2(SD)           LACP   Gig0/1(D) Gig0/2(D) 
3      Po3(SU)           LACP   Fa0/23(P) Fa0/24(P)
````

##### Verify trunk interfaces
On S2 and S3:
````
show interfaces trunk
````


##### Verify Port-channel 3
````
show interfaces port-channel 3
````


##### Verify STP on S1
````
S1# show spanning-tree active
````



---



#### Configure S1 as the primary Root Bridge


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/2f630f00-a2e5-4dee-b55d-ae4cf7e59550" />


##### Configure Root Bridge on S1
````
S1# configure terminal
S1(config)# spanning-tree vlan 1 root primary
S1(config)# end
S1# write memory
````


#####Verify Root Bridge on S1
````
S1# show spanning-tree active
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    24577
             Address     000A.F313.2395
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    24577  (priority 24576 sys-id-ext 1)
             Address     000A.F313.2395
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Po2              Desg FWD 3         128.28   P2p
Po1              Desg FWD 12        128.27   P2p
````



Now we got successful.

----




#### Now we got successful to completed the Lab:



<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/f7bb6bba-8caa-40ad-b889-eb0470df7eb3" />


Now we got full score.

-----------------


### Summary Configuration Commands

#### Full configuration for S1

````
enable
configure terminal
hostname S1
no ip domain-lookup

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 1 mode desirable
exit

interface port-channel 1
description PAGP_TO_S3
switchport mode trunk
exit

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 2 mode active
exit

interface port-channel 2
description LACP_TO_S2
switchport mode trunk
exit

spanning-tree vlan 1 root primary

line console 0
logging synchronous
exit

end
````


#### Full configuration for S2
````
enable
configure terminal
hostname S2
no ip domain-lookup

interface range gigabitEthernet 0/1 - 2
shutdown
switchport mode trunk
channel-group 2 mode active
exit

interface port-channel 2
description LACP_TO_S1
switchport mode trunk
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 3 mode passive
exit

interface port-channel 3
description LACP_TO_S3
switchport mode trunk
exit

line console 0
logging synchronous
exit

end
````



#### Full configuration for S3
````
enable
configure terminal
hostname S3
no ip domain-lookup

interface range fastEthernet 0/21 - 22
shutdown
switchport mode trunk
channel-group 1 mode desirable
exit

interface port-channel 1
description PAGP_TO_S1
switchport mode trunk
exit

interface range fastEthernet 0/23 - 24
shutdown
switchport mode trunk
channel-group 3 mode active
exit

interface port-channel 3
description LACP_TO_S2
switchport mode trunk
exit

line console 0
logging synchronous
exit

end
````


-----


#### Enable all member interfaces


##### On S1
````
configure terminal

interface port-channel 1
no shutdown
exit

interface port-channel 2
no shutdown
exit

interface range fastEthernet 0/21 - 22
no shutdown
exit

interface range gigabitEthernet 0/1 - 2
no shutdown
exit

end
write memory
````



##### On S2
````
configure terminal

interface port-channel 2
no shutdown
exit

interface port-channel 3
no shutdown
exit

interface range gigabitEthernet 0/1 - 2
no shutdown
exit

interface range fastEthernet 0/23 - 24
no shutdown
exit

end
write memory
````

##### On S3
````
configure terminal

interface port-channel 1
no shutdown
exit

interface port-channel 3
no shutdown
exit

interface range fastEthernet 0/21 - 24
no shutdown
exit

end
write memory
````



------------------

