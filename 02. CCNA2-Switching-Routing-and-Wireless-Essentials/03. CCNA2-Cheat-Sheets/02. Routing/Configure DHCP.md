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

In this mean:
````mermaid
flowchart TB
    subgraph LAN1["LAN 1 — 192.168.1.0/24"]
        direction LR
        A[".0<br/>Network"]
        B[".1 – .10<br/>10 Excluded"]
        C[".11 – .254<br/>244 Available"]
        D[".255<br/>Broadcast"]

        A ~~~ B ~~~ C ~~~ D
    end

    subgraph LAN2["LAN 2 — 192.168.2.0/24"]
        direction LR
        E[".0<br/>Network"]
        F[".1 – .10<br/>10 Excluded"]
        G[".11 – .254<br/>244 Available"]
        H[".255<br/>Broadcast"]

        E ~~~ F ~~~ G ~~~ H
    end

    LAN1 ~~~ LAN2

    classDef reserved fill:#334155,stroke:#94a3b8,color:#f8fafc,stroke-width:2px
    classDef excluded fill:#7f1d1d,stroke:#ef4444,color:#fecaca,stroke-width:2px
    classDef available fill:#14532d,stroke:#22c55e,color:#bbf7d0,stroke-width:2px

    class A,D,E,H reserved
    class B,F excluded
    class C,G available

    style LAN1 fill:#0f172a,stroke:#475569,color:#f8fafc,stroke-width:2px
    style LAN2 fill:#0f172a,stroke:#475569,color:#f8fafc,stroke-width:2px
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
**Output:**
````
Pool LAN1 :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.1.1          192.168.1.1      - 192.168.1.254     0    / 2     / 254

Pool LAN2 :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.2.1          192.168.2.1      - 192.168.2.254     0    / 2     / 254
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

<img width="977" height="668" alt="image" src="https://github.com/user-attachments/assets/6983d525-970d-4b81-b456-f2f16e214265" />



Then repeat it all **PC**.


------



## Part 7: Verify DHCP Server Configuration & Test:


### Verify DHCP bindngs


on router:
````
DHCP-Server# show ip dhcp binding
````

**Output:**
````
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.11     000C.85E3.0315           --                     Automatic
192.168.1.12     0090.2B22.640D           --                     Automatic
192.168.1.13     00D0.BCCB.D3D6           --                     Automatic
192.168.2.11     0001.C711.C6E3           --                     Automatic
192.168.2.12     0090.0C14.32B7           --                     Automatic
192.168.2.13     000B.BE8E.1D0D           --                     Automatic
````





#### Test

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d0d1286c-20eb-4500-8bdd-82c523ff9d61" />



Now in this after we send message to different computer, and now it have connectivity.


------



#### Now we completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/e6d36f65-f619-48cd-8583-9def229a75f3" />




-----------------



## Summary Configuration Commands


### DHCP-Server - full Configuration
````
enable
configure terminal
hostname DHCP-Server
no ip domain-lookup
service dhcp

interface fastEthernet 0/0
description CONNECTION_TO_SW1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface fastEthernet 0/1
description CONNECTION_TO_SW2
ip address 192.168.2.1 255.255.255.0
no shutdown
exit

ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10

ip dhcp pool LAN1
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
exit

ip dhcp pool LAN2
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
dns-server 8.8.8.8
exit

line console 0
logging synchronous
exit

end
write memory
````



### SW1 - Full Configuration

````
enable
configure terminal
hostname SW1
no ip domain-lookup

interface range fastEthernet 0/1 - 3
switchport mode access
switchport access vlan 1
spanning-tree portfast
no shutdown
exit

interface fastEthernet 0/4
description CONNECTION_TO_DHCP_SERVER
switchport mode access
switchport access vlan 1
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````





### SW2 - Full Configuration

````
enable
configure terminal
hostname SW2
no ip domain-lookup

interface range fastEthernet 0/2 - 4
switchport mode access
switchport access vlan 1
spanning-tree portfast
no shutdown
exit

interface fastEthernet 0/1
description CONNECTION_TO_DHCP_SERVER
switchport mode access
switchport access vlan 1
no shutdown
exit

line console 0
logging synchronous
exit

end
write memory
````



-----------
