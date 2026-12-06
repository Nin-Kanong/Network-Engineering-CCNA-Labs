<h1 align="center"> Configure EtherChannel LACP on Cisco Switch </h1>


---


## Part 1: Introduction to Etherchannel

**EtherChannel** is a technology that combines multiple physical Ethernet links into a single logical link called a Port-channel.


#### Before EtherChannel

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/7da12450-0c61-45cd-af14-451c723a7c3e" />



#### After EtherChannel

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/11500026-3740-49f7-b90f-730e5836e18e" />

---


### Structures

````mermaid
flowchart TD
    SW1["SW1 - Cisco 2960<br/>LACP Active"]
    SW2["SW2 - Cisco 2960<br/>LACP Passive"]

    SW1 ---|"Fa0/1 ↔ Fa0/1"| SW2
    SW1 ---|"Fa0/2 ↔ Fa0/2"| SW2

    SW1 ---|"Fa0/3"| PC1["PC1<br/>192.168.1.10/24"]
    SW2 ---|"Fa0/3"| PC2["PC2<br/>192.168.1.20/24"]

    classDef switch fill:#164e63,stroke:#0891b2,color:#ffffff
    classDef pc fill:#172554,stroke:#3b82f6,color:#dbeafe

    class SW1,SW2 switch
    class PC1,PC2 pc

    linkStyle 0,1 stroke:#22c55e,stroke-width:3px
    linkStyle 2,3 stroke:#64748b,stroke-width:2px
````


---


#### Benefits of EtherChannel
- Increases aggregate network bandwidth.
- Provides physical link redundancy.
- Distributes traffic across multiple physical links.
- Allows connectivity to continue if one member link fails.
- Allows STP to manage the bundle as one logical interface.



#### What is LACP?
**LACP (Link Aggregation Control Protocol)** is an IEEE-standard protocol used to negotiate and automatically establish link aggregation between network devices.


| Information           | Description                              |
| --------------------- | ---------------------------------------- |
| **Full name**         | Link Aggregation Control Protocol (LACP) |
| **Standard**          | IEEE 802.1AX, formerly 802.3ad           |
| **Protocol type**     | Open standard                            |
| **OSI layer**         | Layer 2 (Data Link Layer)                |
| **Negotiation modes** | Active and Passive                       |
| **Logical interface** | Port-channel                             |


##### LACP modes

| Mode        | Description                   |
| ----------- | ----------------------------- |
| **Active**  | Initiates LACP negotiation.   |
| **Passive** | Responds to LACP negotiation. |


----


## Part 2: Build the network topology

### Network topology

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/ba691c0e-6f19-4dcf-8c36-5fe6f723e5d6" />



#### Connect SW1 to SW2

Select **Connections** → **Copper Cross-Over**, and connect:

- **SW1** ``FastEthernet0/1`` → **SW2** ``FastEthernet0/1``

- **SW1** ``FastEthernet0/2`` → **SW2** ``FastEthernet0/2``


#### Connect computers


Select **Connections** → **Copper Straight-Through**, and connect:

- **PC1** ``FastEthernet0`` → **SW1** ``FastEthernet0/3``

- **PC2** ``FastEthernet0`` → **SW2** ``FastEthernet0/3``


#### Observe the network

Before configuring EtherChannel, STP should eventually block one redundant switch port.

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/c1d10090-7260-4d95-911c-da4c931dc656" />



> The orange port is normal. Which switch has the blocked port depends on the STP election.


---



## Part 3: Configure IP Address

### IP addressing table:

| Device | IP Address     | Subnet Mask     | VLAN |
| ------ | -------------- | --------------- | ---- |
| PC1    | `192.168.1.10` | `255.255.255.0` | 1    |
| PC2    | `192.168.1.20` | `255.255.255.0` | 1    |


#### Configure PC1

Go to **PC1** → **Desktop** → **IP Configuration** → **Static**:

Here is the information from the screenshot formatted as a Markdown table:

| Field | Value |
| :--- | :--- |
| **Configuration Type** | Static |
| **IPv4 Address** | ``192.168.1.10`` |
| **Subnet Mask** | ``255.255.255.0`` |
| **Default Gateway** | 0.0.0.0 |
| **DNS Server** | 0.0.0.0 |


#### Configure PC2

Go to **PC2** → **Desktop** → **IP Configuration** → **Static**:

Here is the information from the screenshot formatted as a Markdown table:

| Field | Value |
| :--- | :--- |
| **Configuration Type** | Static |
| **IPv4 Address** | ``192.168.1.20`` |
| **Subnet Mask** | ``255.255.255.0`` |
| **Default Gateway** | 0.0.0.0 |
| **DNS Server** | 0.0.0.0 |



### Test connectivity before configuring EtherChannel

Go to **PC1** → **Desktop** → **Command Prompt**, then enter:
````cmd
ping 192.168.1.20
````





----



## Part 4: Configure EtherChannel LACP


### Configure SW1 — LACP Active

Click **SW1** → **CLI**, then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
````


#### Then select physical interfaces:
````
SW1(config)# interface range fastEthernet 0/1 - 2
````


> This selects both ``Fa0/1`` and ``Fa0/2`` so that they can be configured together.

#### Configure interfaces as access ports
````
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 1
````


> Both physical interfaces must have compatible switchport settings.




#### Configure LACP Active:
````
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
````


> In this it will creates EtherChannel group 1 and enables LACP negotiation in Active mode.

> The switch automatically creates the logical interface ``Port-channel1``.


#### Configure Port-channel 1
````
SW1(config)# interface port-channel 1
SW1(config-if)# description LACP_TO_SW2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 1
SW1(config-if)# no shutdown
SW1(config-if)# exit
````


#### Configure PC1 access port

````
SW1(config)# interface fastEthernet 0/3
SW1(config-if)# description CONNECTION_TO_PC1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 1
SW1(config-if)# spanning-tree portfast
SW1(config-if)# no shutdown
SW1(config-if)# exit
````




#### Save configuration
````
SW1(config)# end
SW1# write memory
````



----


### Configure SW2 - LACP Passive

Click **SW2** → **CLI**, then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup
````


#### Select physical interface
````
SW2(config)# interface range fastEthernet 0/1 - 2
````



#### Configure interfaces as access ports

````
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 1
````


#### Configure LACP Passive
````
SW2(config-if-range)# channel-group 1 mode passive
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit
````


> In this **SW2** will respond to the LACP negotiation initiated by **SW1**.


#### Configure Port-channel 1
````
SW2(config)# interface port-channel 1
SW2(config-if)# description LACP_TO_SW1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 1
SW2(config-if)# no shutdown
SW2(config-if)# exit
````


#### Configure PC2 access port
````
SW2(config)# interface fastEthernet 0/3
SW2(config-if)# description CONNECTION_TO_PC2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 1
SW2(config-if)# spanning-tree portfast
SW2(config-if)# no shutdown
SW2(config-if)# exit
````


#### Save configuration
````
SW2(config)# end
SW2# write memory
````



#### How LACP works between SW1 and SW2

In this how **LACP** works between **SW1** and **SW2**:

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/68376eb5-bcc0-4f3a-b3d8-0675e7d47491" />



Now after confured now it working all:

<img width="1237" height="567" alt="image" src="https://github.com/user-attachments/assets/5795a9ff-bc4d-4776-8742-41c494bc2c7c" />



----



## Part 5: Verify EtherChannel configuration


### SW1


#### Verify EtherChannel summary


On **SW1**:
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


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P)
````

Now it working.


| Information | Meaning                               |
| ----------- | ------------------------------------- |
| `Group 1`   | EtherChannel group number             |
| `Po1`       | Port-channel 1                        |
| `S`         | Layer 2 EtherChannel                  |
| `U`         | Port-channel is in use                |
| `LACP`      | Negotiation protocol                  |
| `Fa0/1(P)`  | FastEthernet 0/1 successfully bundled |



#### Verify STP after configuring EtherChannel

On **SW1**:
````
SW1# show spanning-tree
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0030.A370.5870
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0030.A370.5870
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/3            Desg FWD 19        128.3    P2p
Po1              Desg FWD 12        128.27   P2p
````


---



### SW2


#### Verify EtherChannel summary


On **SW2**:
````
SW2# show etherchannel summary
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

1      Po1(SU)           LACP   Fa0/1(P) Fa0/2(P)
````

| Information | Meaning                               |
| ----------- | ------------------------------------- |
| `Group 1`   | EtherChannel group number             |
| `Po1`       | Port-channel 1                        |
| `S`         | Layer 2 EtherChannel                  |
| `U`         | Port-channel is in use                |
| `LACP`      | Negotiation protocol                  |
| `Fa0/1(P)`  | FastEthernet 0/1 successfully bundled |
| `Fa0/2(P)`  | FastEthernet 0/2 successfully bundled |



#### Verify STP after configuring EtherChannel

On **SW2**:
````
SW2# show spanning-tree
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0030.A370.5870
             Cost        12
             Port        27(Port-channel1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0090.0CE4.6D8D
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/3            Desg FWD 19        128.3    P2p
Po1              Root FWD 12        128.27   P2p
````

Now we completed all and full of LACP.


---


### Now we got successful to configure LACP


<img width="1912" height="1062" alt="image" src="https://github.com/user-attachments/assets/11224110-9732-4c68-b4df-7ce17398da32" />



---


## Summary configuration


### SW1 - Full configuration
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


### SW2 - Full configuration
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




### verification commands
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




Now we completed all.


------
