<h1 align="center"> Configure First Hop Redundancy Protocol (FHRP) </h1>


---


## **Packet Tracer – Network Topology and Device Configuration**

### **Devices to Add in Packet Tracer**

| **Device** | **Model**     | **Name** | **Quantity** |
| ---------- | ------------- | -------- | ------------ |
| Router     | Cisco 2911    | Router0  | 1            |
| Router     | Cisco 2911    | Router1  | 1            |
| Switch     | Cisco 2950-24 | Switch0  | 1            |
| Switch     | Cisco 2950-24 | Switch1  | 1            |
| Laptop     | Laptop-PT     | Laptop0  | 1            |
| Laptop     | Laptop-PT     | Laptop1  | 1            |
| **Total**  |               |          | **6**        |

### **Packet Tracer – Device Renaming Table**

| **Device Type** | **Model**     | **Original Name** | **New Name** |
| --------------- | ------------- | ----------------- | ------------ |
| Router          | Cisco 2911    | Router0           | `R1`         |
| Router          | Cisco 2911    | Router1           | `R2`         |
| Switch          | Cisco 2950-24 | Switch0           | `SW1`        |
| Switch          | Cisco 2950-24 | Switch1           | `SW2`        |
| Laptop          | Laptop-PT     | Laptop0           | `Laptop1`    |
| Laptop          | Laptop-PT     | Laptop1           | `Laptop2`    |

### **Topology and Cable Connections**

#### **Packet Tracer – Device Topology Diagram**

<img width="1136" height="1172" alt="image" src="https://github.com/user-attachments/assets/83014275-8581-43c9-8518-26dbf8e57fc1" />


#### **Ethernet Cable Connection Table**

**Cable Type: Copper Straight-Through for all six connections.**

| **No.**   | **Source** | **Port** | **Destination** | **Port** | **Cable Type**          |
| --------- | ---------- | -------- | --------------- | -------- | ----------------------- |
| 1         | R1         | G0/0     | SW1             | Fa0/1    | Copper Straight-Through |
| 2         | R2         | G0/0     | SW1             | Fa0/2    | Copper Straight-Through |
| 3         | R1         | G0/1     | SW2             | Fa0/2    | Copper Straight-Through |
| 4         | R2         | G0/1     | SW2             | Fa0/1    | Copper Straight-Through |
| 5         | Laptop1    | Fa0      | SW1             | Fa0/3    | Copper Straight-Through |
| 6         | Laptop2    | Fa0      | SW2             | Fa0/3    | Copper Straight-Through |
| **Total** |            |          |                 |          | **6 Cables**            |


---

### **Physical Connection Summary**

| **No.** | **Source Device** | **Destination Device** | **Cable**               |
| ------- | ----------------- | ---------------------- | ----------------------- |
| 1       | R1                | SW1                    | Copper Straight-Through |
| 2       | R2                | SW1                    | Copper Straight-Through |
| 3       | R1                | SW2                    | Copper Straight-Through |
| 4       | R2                | SW2                    | Copper Straight-Through |
| 5       | Laptop1           | SW1                    | Copper Straight-Through |
| 6       | Laptop2           | SW2                    | Copper Straight-Through |

**Important:** Use this six-cable topology consistently. There is no direct R1-to-R2 cable in this design. Both routers connect to both switches, creating two LAN segments.

---



## Final Architecture


<img width="1881" height="686" alt="image" src="https://github.com/user-attachments/assets/79eb2345-6e56-4796-ac33-de78f1661370" />




---



## Configure Router (R1)

Click **R1** → **CLI**, If prompted ``Would you like to enter the initial configuration dialog? [yes/no]:`` just enter `no`.

### **Basic configuration**
Enter these commands in order:
```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# service dhcp
```


### **Configure R1's LAN 1 interface**:
````
R1 connects to SW1 through GigabitEthernet0/0.
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# description TO_SW1_FA0/1_LAN1
R1(config-if)# ip address 192.168.1.2 255.255.255.0
R1(config-if)# standby 1 ip 192.168.1.1
R1(config-if)# standby 1 priority 110
R1(config-if)# standby 1 preempt
R1(config-if)# no shutdown
R1(config-if)# exit
````

#### **Explanation**

| **Command**              | **Purpose**                                                                      |
| ------------------------ | -------------------------------------------------------------------------------- |
| `ip address`             | Assigns R1's physical interface IP address.                                      |
| `standby 1 ip`           | Configures the HSRP virtual gateway for LAN 1.                                   |
| `standby 1 priority 110` | Gives R1 higher priority to become the active router for LAN 1.                  |
| `standby 1 preempt`      | Allows R1 to regain active status when it recovers and has the highest priority. |
| `no shutdown`            | Enables the router interface.                                                    |

> **Note:** HSRP (Hot Standby Router Protocol) provides gateway redundancy. Clients use the virtual IP address as their default gateway instead of depending on one physical router.



### Configure R1's LAN 2 interface
```
R1 connects to SW2 through GigabitEthernet0/1.
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# description TO_SW2_FA0/2_LAN2
R1(config-if)# ip address 192.168.2.2 255.255.255.0
R1(config-if)# standby 2 ip 192.168.2.1
R1(config-if)# standby 2 priority 90
R1(config-if)# standby 2 preempt
R1(config-if)# no shutdown
R1(config-if)# exit
```


> R1 has a lower priority for LAN 2, so R2 should become the active router for that LAN.



### Exclude reserved DHCP addresses
We reserve ``.1–.9`` for gateways and static devices and ``.201–.254`` for future use.

```
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
R1(config)# ip dhcp excluded-address 192.168.1.201 192.168.1.254
```
```
R1(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.9
R1(config)# ip dhcp excluded-address 192.168.2.201 192.168.2.254
```

The DHCP allocation range is therefore `.10–.200` on each LAN.



### Create DHCP pool LAN1
```
R1(config)# ip dhcp pool LAN1
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit
```

### Create DHCP Pool LAN2

```
R1(config)# ip dhcp pool LAN2
R1(dhcp-config)# network 192.168.2.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.2.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit
```



### Finish and save
```
R1(config)# end
R1# write memory
```




--------


## Configure R2 - secondary HSRP router
Click **R2** → **CLI**.

### Basic configuration
```
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# no ip domain-lookup
```


### Configure LAN 1
```
R2 connects to SW1 through GigabitEthernet0/0.
R2(config)# interface gigabitEthernet 0/0
R2(config-if)# description TO_SW1_FA0/2_LAN1
R2(config-if)# ip address 192.168.1.3 255.255.255.0
R2(config-if)# standby 1 ip 192.168.1.1
R2(config-if)# standby 1 priority 100
R2(config-if)# standby 1 preempt
R2(config-if)# no shutdown
R2(config-if)# exit
```



### Configure LAN 2
```
R2 connects to SW2 through GigabitEthernet0/1.
R2(config)# interface gigabitEthernet 0/1
R2(config-if)# description TO_SW2_FA0/1_LAN2
R2(config-if)# ip address 192.168.2.3 255.255.255.0
R2(config-if)# standby 2 ip 192.168.2.1
R2(config-if)# standby 2 priority 110
R2(config-if)# standby 2 preempt
R2(config-if)# no shutdown
R2(config-if)# exit
```


### Save configuration
```
R2(config)# end
R2# write memory
```


------


## Configure SW1 - LAN 1
Click **SW1** → **CLI**.

### Basic configuration
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
```


### Create VLAN 10
```
SW1(config)# vlan 10
SW1(config-vlan)# name LAN1
SW1(config-vlan)# exit
```


### Configure R1 connection on Fa0/1
```
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# description TO_R1_G0/0
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# no shutdown
SW1(config-if)# exit
```


### Configure R2 connection on Fa0/2
```
SW1(config)# interface fastEthernet 0/2
SW1(config-if)# description TO_R2_G0/0
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# no shutdown
SW1(config-if)# exit
```


### Configure Laptop1 connection on Fa0/3
```
SW1(config)# interface fastEthernet 0/3
SW1(config-if)# description TO_LAPTOP1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# spanning-tree portfast
SW1(config-if)# no shutdown
SW1(config-if)# exit
```


### Configure switch management IP
```
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.1.4 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
```

### Save
```
SW1(config)# end
SW1# write memory
```


-------------



## Configure SW2 - LAN 2
Click **SW2** → **CLI**.



### Basic configuration
```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup
```


### Create VLAN 20
```
SW2(config)# vlan 20
SW2(config-vlan)# name LAN2
SW2(config-vlan)# exit
```


### Configure R2 connection on Fa0/1
```
SW2(config)# interface fastEthernet 0/1
SW2(config-if)# description TO_R2_G0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# no shutdown
SW2(config-if)# exit
```


### Configure R1 connection on Fa0/2
```
SW2(config)# interface fastEthernet 0/2
SW2(config-if)# description TO_R1_G0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# no shutdown
SW2(config-if)# exit
```


 

### Configure Laptop2 connection on Fa0/3
```
SW2(config)# interface fastEthernet 0/3
SW2(config-if)# description TO_LAPTOP2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# spanning-tree portfast
SW2(config-if)# no shutdown
SW2(config-if)# exit
```



### Configure switch management IP
```
SW2(config)# interface vlan 20
SW2(config-if)# ip address 192.168.2.4 255.255.255.0
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip default-gateway 192.168.2.1
```

 
 
### Save
```
SW2(config)# end
SW2# write memory
```



----


## **Configure Laptop1 and Laptop2 to Use DHCP**

Do this on both laptops.

### **Laptop1**

1. Click Laptop1.
2. Select **Desktop**.
3. Open **IP Configuration**.
4. Select **DHCP**.

<img width="868" height="677" alt="image" src="https://github.com/user-attachments/assets/c58d991f-939f-42a9-8aaf-97fa6fd80ef6" />



**Laptop2**

1. Click Laptop2.
2. Select **Desktop**.
3. Open **IP Configuration**.
4. Select **DHCP**.


<img width="870" height="690" alt="image" src="https://github.com/user-attachments/assets/1730ce87-0766-48ce-828e-7962c5c1c8e0" />



Mow we completed the lab.



------


### Now we got successful to configure **FHRP**:


<img width="1901" height="1077" alt="image" src="https://github.com/user-attachments/assets/9663803e-517f-4719-9eb4-8ca0f942264a" />



------------------
