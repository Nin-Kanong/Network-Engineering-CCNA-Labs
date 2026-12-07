<h1 align="center"> Configure DHCP </h1>


---


### Addressing Table

| Device      | Interface | IPv4 Address | Subnet Mask   | Default Gateway |
| ----------- | --------- | ------------ | ------------- | --------------- |
| DHCP-Server | Fa0/0     | 192.168.1.1  | 255.255.255.0 | N/A             |
| DHCP-Server | Fa0/1     | 192.168.2.1  | 255.255.255.0 | N/A             |
| PC0         | Fa0       | DHCP         | DHCP          | DHCP            |
| PC1         | Fa0       | DHCP         | DHCP          | DHCP            |
| PC2         | Fa0       | DHCP         | DHCP          | DHCP            |
| PC3         | Fa0       | DHCP         | DHCP          | DHCP            |
| PC4         | Fa0       | DHCP         | DHCP          | DHCP            |
| PC5         | Fa0       | DHCP         | DHCP          | DHCP            |

#### **Network Table**

| Setting                | LAN 1           | LAN 2           |
| ---------------------- | --------------- | --------------- |
| Network address        | `192.168.1.0`   | `192.168.2.0`   |
| Subnet mask            | `255.255.255.0` | `255.255.255.0` |
| Prefix length          | `/24`           | `/24`           |
| Default gateway        | `192.168.1.1`   | `192.168.2.1`   |
| Broadcast address      | `192.168.1.255` | `192.168.2.255` |
| DHCP pool name         | `LAN1`          | `LAN2`          |
| Total usable addresses | 254             | 254             |


---




## Part 1: Build The Network 

### Obtain the required devices

#### **Required Equipment**

| Device         | Model                   | Quantity |
| -------------- | ----------------------- | -------- |
| Router         | Cisco 2811              | 1        |
| Switch         | Cisco 2960-24TT         | 2        |
| Computer       | PC-PT                   | 6        |
| Ethernet cable | Copper Straight-Through | 8        |


#### Name the devices

| Device     | Display Name |
| ---------- | ------------ |
| Router     | DHCP-Server  |
| Switch 1   | SW1          |
| Switch 2   | SW2          |
| Computer 1 | PC0          |
| Computer 2 | PC1          |
| Computer 3 | PC2          |
| Computer 4 | PC3          |
| Computer 5 | PC4          |
| Computer 6 | PC5          |

---


### Connect the devices

In this we use **Copper Straight-Through**.



#### **Cable Connection Table**

| Source      | Interface | Destination | Interface |
| ----------- | --------- | ----------- | --------- |
| DHCP-Server | Fa0/0     | SW1         | Fa0/4     |
| DHCP-Server | Fa0/1     | SW2         | Fa0/1     |
| SW1         | Fa0/1     | PC0         | Fa0       |
| SW1         | Fa0/2     | PC1         | Fa0       |
| SW1         | Fa0/3     | PC2         | Fa0       |
| SW2         | Fa0/2     | PC3         | Fa0       |
| SW2         | Fa0/3     | PC4         | Fa0       |
| SW2         | Fa0/4     | PC5         | Fa0       |


---

### Final Network Topology

<img width="1562" height="702" alt="image" src="https://github.com/user-attachments/assets/93e5da8a-6c63-4bdb-a411-d70d2ba9b3e2" />



-----


## Part 2: Configure The Cisco Router

### Configure router setting

Click on **Router** -> **CLI**, then if the initial configuration dialog appears, enter ``no`` and enter:
````
Router> enable
Router# configure terminal
Router(config)# hostname DHCP-Server
DHCP-Server(config)# no ip domain-lookup
DHCP-Server(config)# service dhcp
````


### Configure FastEthernet 0/0 for LAN 1

Configure the router interface connected to **SW1**:
````
DHCP-Server(config)# interface fastEthernet 0/0
DHCP-Server(config-if)# description CONNECTION_TO_SW1
DHCP-Server(config-if)# ip address 192.168.1.1 255.255.255.0
DHCP-Server(config-if)# no shutdown
DHCP-Server(config-if)# exit
````


### Configure FastEthernet 0/1 for LAN 2
````
DHCP-Server(config)# interface fastEthernet 0/1
DHCP-Server(config-if)# description CONNECTION_TO_SW2
DHCP-Server(config-if)# ip address 192.168.2.1 255.255.255.0
DHCP-Server(config-if)# no shutdown
DHCP-Server(config-if)# exit
DHCP-Server(config)# end
````



Then after completed, then verify it:
````
DHCP-Server# show ip interface brief
````
**Output:**
````
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        192.168.1.1     YES manual up                    up 
FastEthernet0/1        192.168.2.1     YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
````

Now we see it **Up**:
````
FastEthernet0/0        192.168.1.1     YES manual up                    up 
FastEthernet0/1        192.168.2.1     YES manual up                    up 
````

----



## Part 3: Configure The DHCP Server

### Configure excluded IPv4 addresses
Before creating DHCP pools, reserve the first 10 IP addresses in each network for routers, servers, printers and other static devices.
````
DHCP-Server# configure terminal
DHCP-Server(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
DHCP-Server(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.10
````



### Create DHCP Pool for LAN 1

**Create the DHCP Pool**: 
````
DHCP-Server(config)# ip dhcp pool LAN1
````

**Configure the network address**:
````
DHCP-Server(dhcp-config)# network 192.168.1.0 255.255.255.0
````

**Configure the default gateway**:
````
DHCP-Server(dhcp-config)# default-router 192.168.1.1
````


**Configure the DNS server**:
````
DHCP-Server(dhcp-config)# dns-server 8.8.8.8
DHCP-Server(dhcp-config)# exit
````



----


### Create DHCP Pool for LAN 2
**Create the DHCP pool**:
````
DHCP-Server(config)# ip dhcp pool LAN2
````

**Configure the network address**:
````
DHCP-Server(dhcp-config)# network 192.168.2.0 255.255.255.0
````

**Configure the default gateway**:
````
DHCP-Server(dhcp-config)# default-router 192.168.2.1
````

**Configure the DNS server**:
````
DHCP-Server(dhcp-config)# dns-server 8.8.8.8
DHCP-Server(dhcp-config)# exit
DHCP-Server(config)# end
DHCP-Server# write memory
````



After complted all, then verify it:
````
DHCP-Server# show ip dhcp pool
````




----



## Part 4: Configure Cisco Switches

### Configure SW1
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup

SW1(config)# interface range fastEthernet 0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 1
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit

SW1(config)# interface fastEthernet 0/4
SW1(config-if)# description CONNECTION_TO_DHCP_SERVER
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 1
SW1(config-if)# no shutdown
SW1(config-if)# exit

SW1(config)# end
SW1# write memory
````



### Configure SW2

````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup

SW2(config)# interface range fastEthernet 0/2 - 4
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 1
SW2(config-if-range)# spanning-tree portfast
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit

SW2(config)# interface fastEthernet 0/1
SW2(config-if)# description CONNECTION_TO_DHCP_SERVER
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 1
SW2(config-if)# no shutdown
SW2(config-if)# exit

SW2(config)# end
SW2# write memory
````




--------





## Part 5: Configure DHCP Clients

### Configure PC0 to receive an IP address

Click on **PC1**, then go to **Desktop** → **IP Configuration** → **DHCP**:




Then repeat it all **PC**.

















