<h1 align="center"> 6.2.4 - Configure EtherChannel </h1>



---


### Lab Guide



---


### Port Channel Table

| Channel Group | Ports                              | Protocol        |
| ------------- | ---------------------------------- | --------------- |
| 1             | S1: F0/21, F0/22; S3: F0/21, F0/22 | PAgP            |
| 2             | S1: G0/1, G0/2; S2: G0/1, G0/2     | LACP            |
| 3             | S2: F0/23, F0/24; S3: F0/23, F0/24 | Negotiated LACP |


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


#### Verify existing interface configurations

##### On S1
````
S1# show interfaces | include Ethernet
S1# show interfaces status
S1# show interfaces trunk
````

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

**On S3:**
````
S3# show interfaces trunk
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



----



#### Step 2: Verify Port Channel 1 status

##### Verify S1
````
S1# show etherchannel summary
````

##### Verify S3
````
S3# show etherchannel summary
````



##### Verify trunk interfaces
On S1 and S3:
````
show interfaces trunk
````



##### Verify STP
````
show spanning-tree
````



##### Verify logical interface status
````
show interfaces port-channel 1
````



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


##### Verify S2
````
S2# show etherchannel summary
````





##### Verify trunk status
On S1 and S2:
````
show interfaces trunk
````



##### Verify Port-channel 2
````
show interfaces port-channel 2
````



##### Verify spanning tree
````
show spanning-tree
````




-----------


### Part 4: Configure a Redundant EtherChannel Link


In this we will configure Port-channel 3 between S2 and S3 using LACP Passive and Active modes.


#### Step 1: Configure Port Channel 3

<img width="300" height="146" alt="download" src="https://github.com/user-attachments/assets/d8043f3a-e500-4947-9e14-33a987e15fd1" />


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




----




#### Step 2: Verify Port Channel 3 status


##### Verify S2
````
S2# show etherchannel summary
````


##### Verify S3
````
S3# show etherchannel summary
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












































