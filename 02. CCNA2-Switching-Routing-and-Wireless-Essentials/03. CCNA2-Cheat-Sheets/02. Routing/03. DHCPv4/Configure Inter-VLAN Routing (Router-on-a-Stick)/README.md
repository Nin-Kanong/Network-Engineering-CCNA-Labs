<h1 align="center"> Configure Inter-VLAN Routing (Router-on-a-Stick) </h1>


----


### Objectives
- Build a network with one router, one multilayer switch and four computers.
- Create VLAN 2 (Sales) and VLAN 3 (EGR).
- Assign switch access ports to their respective VLANs.
- Configure an IEEE 802.1Q trunk.
- Configure router subinterfaces.
- Implement Inter-VLAN Routing using Router-on-a-Stick.
- Verify VLAN configuration and test network connectivity.

---



### Network Topology


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/7190b244-b406-4e50-bf17-50f0f20d1897" />




-----


## Part 1: Build the Network



### Obtain the required devices

**Addressing Table**:

| Device | Interface | IPv4 Address | Subnet Mask   | Default Gateway |
| ------ | --------- | ------------ | ------------- | --------------- |
| R1     | Fa0/0     | No IP        | N/A           | N/A             |
| R1     | Fa0/0.2   | 10.10.10.100 | 255.255.255.0 | N/A             |
| R1     | Fa0/0.3   | 20.20.20.100 | 255.255.255.0 | N/A             |
| PC1    | Fa0       | 10.10.10.1   | 255.255.255.0 | 10.10.10.100    |
| PC2    | Fa0       | 10.10.10.2   | 255.255.255.0 | 10.10.10.100    |
| PC4    | Fa0       | 20.20.20.4   | 255.255.255.0 | 20.20.20.100    |
| PC5    | Fa0       | 20.20.20.5   | 255.255.255.0 | 20.20.20.100    |

**VLAN Table**:

| VLAN ID | VLAN Name | Network       | Default Gateway | Devices  |
| ------- | --------- | ------------- | --------------- | -------- |
| 2       | Sales     | 10.10.10.0/24 | 10.10.10.100    | PC1, PC2 |
| 3       | EGR       | 20.20.20.0/24 | 20.20.20.100    | PC4, PC5 |

**Switch Port Assignment**:

| Interface | Connected Device | Mode   | VLAN |
| --------- | ---------------- | ------ | ---- |
| Fa0/1     | PC1              | Access | 2    |
| Fa0/2     | PC2              | Access | 2    |
| Fa0/4     | PC4              | Access | 3    |
| Fa0/5     | PC5              | Access | 3    |
| Fa0/24    | R1 Fa0/0         | Trunk  | 2, 3 |

---

### Device
| Device            | Model                   | Quantity |
| ----------------- | ----------------------- | -------- |
| Router            | Cisco 2811              | 1        |
| Multilayer Switch | Cisco 3560-24PS         | 1        |
| Computer          | PC-PT                   | 4        |
| Ethernet cable    | Copper Straight-Through | 5        |




### Name the devices
Click the display name below each device and rename it.

| Device            | New Display Name |
| ----------------- | ---------------- |
| Router            | R1               |
| Multilayer Switch | SW1              |
| Computer 1        | PC1              |
| Computer 2        | PC2              |
| Computer 3        | PC4              |
| Computer 4        | PC5              |


### Connect all devices

In this we will use **Copper Straight-Through** all.

#### Cable Connection Table

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| R1     | Fa0/0     | SW1         | Fa0/24    |
| SW1    | Fa0/1     | PC1         | Fa0       |
| SW1    | Fa0/2     | PC2         | Fa0       |
| SW1    | Fa0/4     | PC4         | Fa0       |
| SW1    | Fa0/5     | PC5         | Fa0       |


### Final Network Topology


<img width="1451" height="646" alt="image" src="https://github.com/user-attachments/assets/5920d326-d993-4fc5-8649-4eeb9b25a0fd" />



----





## Part 2: Configure VLANs on the Multilayer Switch

Open **SW1** → **CLI**, if in this it as to enter initial configuration just type `no`.


### Configure basic switch settings
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
SW1(config)# no ip routing
SW1(config)# spanning-tree mode pvst
````



### Create VLAN 2 - Sales

````
SW1(config)# vlan 2
SW1(config-vlan)# name Sales
SW1(config-vlan)# exit
````



### Create VLAN 3 - EGR
````
SW1(config)# vlan 3
SW1(config-vlan)# name EGR
SW1(config-vlan)# exit
SW1(config)# end
````



Then after configured all then verify it:
````
SW1# show vlan brief
````
**Output:**
````
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
2    Sales                            active    
3    EGR                              active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
````





-----



## Part 3: Configure Access Ports

An access port carries traffic for a single VLAN. We must assign each computer's switchport to the correct VLAN.

### Assign Fa0/1 and Fa0/2 to VLAN 2

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/d8fabe68-c641-41ef-af4d-9fbb185192be" />


````
SW1# configure terminal
````

````
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 2
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
````


---


### Assign Fa0/4 and Fa0/5 to VLAN 3

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/651e2017-b746-44c7-9107-27db3c73a19d" />



````
SW1(config)# interface range fastEthernet 0/4 - 5
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 3
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
````
````
SW1(config)# end
````




After we ready configure all, then verify it:
````
SW1# show vlan brief
````
**Output:**
````
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/3, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
2    Sales                            active    Fa0/1, Fa0/2
3    EGR                              active    Fa0/4, Fa0/5
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active
````


Now in this we see:
````
2    Sales                            active    Fa0/1, Fa0/2
3    EGR                              active    Fa0/4, Fa0/5
````

-----



## Part 4: Configure the Trunk Port

A trunk port allows traffic from multiple VLANs to travel over a single physical connection.

In this ``Fa0/24`` on **SW1** connects to ``Fa0/0`` on **R1**. This connection must carry both VLAN 2 and VLAN 3 traffic.

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/b61e2817-55ec-47d6-a14c-87cdc77eb8c4" />



### Configure Fa0/24 as a static trunk
On **SW1**:
````
SW1# configure terminal
SW1(config)# interface fastEthernet 0/24
SW1(config-if)# description TRUNK_TO_R1
SW1(config-if)# switchport
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 2,3
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# end
SW1# write memory
````


Then after we ready to configure it then verify it:
````
SW1# show interfaces trunk
SW1# show interfaces fastEthernet 0/24 switchport
````

<img width="496" height="445" alt="image" src="https://github.com/user-attachments/assets/b5ce7a4f-1af2-41a1-b37a-4d39254c141b" />



Our trunk configuration on SW1 is correct, but the trunk link is not operational yet.
-----



## Part 5: Configure Inter-VLAN Routing on the Router


**Router Subinterface Table:**

| Physical interface | Subinterface | VLAN | IPv4 address |
| :--- | :--- | :--- | :--- |
| **Fa0/0** | Fa0/0.2 | 2 | 10.10.10.100/24 |
| **Fa0/0** | Fa0/0.3 | 3 | 20.20.20.100/24 |

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/00cad25e-0843-479e-b7a5-77f6707d33c4" />



### Configure basic router settings

Click on **R1** -> **CLI**, if in this it as to enter initial configuration just type `no`.

Open **R1** → **CLI**, then enter:
````
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
````




### Activate the physical interface
````
R1(config)# interface fastEthernet 0/0
R1(config-if)# no ip address
R1(config-if)# no shutdown
R1(config-if)# exit
````

> The physical interface does not need an IP address because IP addresses will be configured on its subinterfaces.


### Configure subinterface Fa0/0.2 for VLAN 2
````
R1(config)# interface fastEthernet 0/0.2
R1(config-subif)# description SALES_VLAN_2
R1(config-subif)# encapsulation dot1Q 2
R1(config-subif)# ip address 10.10.10.100 255.255.255.0
R1(config-subif)# exit
````


### Configure subinterface Fa0/0.3 for VLAN 3
````
R1(config)# interface fastEthernet 0/0.3
R1(config-subif)# description EGR_VLAN_3
R1(config-subif)# encapsulation dot1Q 3
R1(config-subif)# ip address 20.20.20.100 255.255.255.0
R1(config-subif)# exit
````
````
R1(config)# end
R1# write memory
````

In this after we have ready configure, then it will shwo this:

<img width="1357" height="592" alt="image" src="https://github.com/user-attachments/assets/74cf826e-1447-409c-a57d-b32330aa1455" />



**In this after we ready configure then verify router subinterfaces:**
````
R1# show ip interface brief
````
**Output:**
````
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  up                    up 
FastEthernet0/0.2      10.10.10.100    YES manual up                    up 
FastEthernet0/0.3      20.20.20.100    YES manual up                    up 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
````

Now we see it **UP**:
````
FastEthernet0/0        unassigned      YES unset  up                    up 
FastEthernet0/0.2      10.10.10.100    YES manual up                    up 
FastEthernet0/0.3      20.20.20.100    YES manual up                    up
````


Then verify routing:
````
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.10.10.0/24 is directly connected, FastEthernet0/0.2
L       10.10.10.100/32 is directly connected, FastEthernet0/0.2
     20.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       20.20.20.0/24 is directly connected, FastEthernet0/0.3
L       20.20.20.100/32 is directly connected, FastEthernet0/0.3
````


Now it correct all.


----



## Part 6: Configure IP Addresses on All Computers


Configure all computers using **Static IP addressing**.

On each **PC**, navigate to **Desktop → IP Configuration → Static**.

| Setting          | PC1             | PC2             | PC4             | PC5             |
| ---------------- | --------------- | --------------- | --------------- | --------------- |
| VLAN ID          | 2               | 2               | 3               | 3               |
| VLAN Name        | Sales           | Sales           | EGR             | EGR             |
| IP Configuration | Static          | Static          | Static          | Static          |
| IPv4 Address     | `10.10.10.1`    | `10.10.10.2`    | `20.20.20.4`    | `20.20.20.5`    |
| Subnet Mask      | `255.255.255.0` | `255.255.255.0` | `255.255.255.0` | `255.255.255.0` |
| Default Gateway  | `10.10.10.100`  | `10.10.10.100`  | `20.20.20.100`  | `20.20.20.100`  |
| DNS Server       | Leave blank     | Leave blank     | Leave blank     | Leave blank     |

<img width="966" height="657" alt="image" src="https://github.com/user-attachments/assets/b67f50d4-2b92-4011-89f0-d8bdb6c5a4bd" />



Then repeat all like in table.


Then test to send messages:

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/6a05e0c3-e65e-4584-9e14-5620d30885a3" />



Now we got successful all.


--------------
