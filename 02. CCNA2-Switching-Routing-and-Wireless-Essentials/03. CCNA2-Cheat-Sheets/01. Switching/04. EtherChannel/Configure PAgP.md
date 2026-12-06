<h1 align="center"> EtherChannel PAgP Configuration on Cisco Switch </h1>



---



## Part 1: Introduction to PAgP

**PAgP (Port Aggregation Protocol)** is a Cisco-proprietary protocol that automatically negotiates and combines multiple physical Ethernet connections into a single logical EtherChannel interface.


### How PAgP works


#### Before PAgP

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/4c7fe2f2-68b7-4dc2-b95e-aff369e9d6db" />


#### After PAgP

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/6610e134-02c7-4c0e-baa3-1c592a0a5f6f" />


----

### Difference between LACP and PAgP

| Feature                 | LACP                              | PAgP                         |
| ----------------------- | --------------------------------- | ---------------------------- |
| **Full name**           | Link Aggregation Control Protocol | Port Aggregation Protocol    |
| **Standard**            | IEEE 802.1AX                      | Cisco proprietary            |
| **Initiating mode**     | Active                            | Desirable                    |
| **Responding mode**     | Passive                           | Auto                         |
| **Negotiation**         | Automatic                         | Automatic                    |
| **Active member links** | Up to 8                           | Up to 8                      |
| **Link redundancy**     | Yes                               | Yes                          |
| **Load balancing**      | Yes                               | Yes                          |
| **Interoperability**    | Multiple vendors                  | Cisco and compatible devices |


### PAgP negotiation modes
| Mode | Description |
| :--- | :--- |
| ``desirable`` | Initiates PAgP negotiation |
| ``auto`` | Responds to PAgP negotiation |
| ``on`` | Forces EtherChannel without negotiation |

````mermaid
flowchart LR
    %% SW1 Configurations
    subgraph SW1["SW1 (Left Side)"]
        D1["Desirable"]
        A1["Auto"]
    end

    %% SW2 Configurations
    subgraph SW2["SW2 (Right Side)"]
        D2["Desirable"]
        A2["Auto"]
    end

    %% Connections and Results
    D1 <-->|Successful| D2
    D1 <-->|Successful| A2
    A1 <-->|Successful| D2
    A1 -.-x|Failed| A2

    %% Styling
    classDef sw1 fill:#2d3748,stroke:#4a5568,stroke-width:2px,color:#fff;
    classDef sw2 fill:#1e3a8a,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef success stroke:#10b981,stroke-width:4px,color:#10b981,font-weight:bold;
    classDef fail stroke:#ef4444,stroke-width:4px,stroke-dasharray: 5 5,color:#ef4444,font-weight:bold;
    
    class D1,A1 sw1;
    class D2,A2 sw2;
````

---


## Part 2: Build The Network Topology


### Network topology

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/5cac3e1a-5862-4ce7-b2a8-3c60c359d0ab" />





### Required devices

| Device                  | Model / Purpose    | Quantity |
| ----------------------- | ------------------ | -------- |
| Switch                  | Cisco 2960-24TT    | ``2``        |
| Computer                | PC-PT              | ``2``        |
| Copper Cross-Over       | Switch connections | ``2``        |
| Copper Straight-Through | PC connections     | ``2``        |



### Physical connections

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| SW1    | Fa0/1     | SW2         | Fa0/1     |
| SW1    | Fa0/2     | SW2         | Fa0/2     |
| SW1    | Fa0/3     | PC1         | Fa0       |
| SW2    | Fa0/3     | PC2         | Fa0       |



### Final Topology

<img width="1151" height="653" alt="image" src="https://github.com/user-attachments/assets/72649845-2c63-4687-8195-d5a19cb3a5b1" />



----


## Configure IP addresses

### IP addressing

| Device | IP Address   | Subnet Mask   |
| ------ | ------------ | ------------- |
| PC1    | 192.168.1.10 | 255.255.255.0 |
| PC2    | 192.168.1.20 | 255.255.255.0 |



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


<img width="932" height="665" alt="image" src="https://github.com/user-attachments/assets/65e5029f-2fda-4821-b152-d20e5db289de" />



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

<img width="922" height="668" alt="image" src="https://github.com/user-attachments/assets/baa97531-1104-4364-a45b-34cae5eac41d" />


---


## Part 3: Configure EtherChannel PAgP


### Configure SW1 - PAgP Desirable

Click **SW1** → **CLI** and enter:

````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
````


#### Select physical interfaces
````
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# shutdown
````
> Temporarily disable both member interfaces while configuring the EtherChannel.


#### Configure access mode
````
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 1
````


#### Configure PAgP Desirable
````
SW1(config-if-range)# channel-group 1 mode desirable
SW1(config-if-range)# exit
````
> This command creates EtherChannel group 1 and actively initiates PAgP negotiation when the member interfaces become operational.


#### Configure Port-channel 1
````
SW1(config)# interface port-channel 1
SW1(config-if)# description PAGP_TO_SW2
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


#### Configure console and exit
````
SW1(config)# line console 0
SW1(config-line)# logging synchronous
SW1(config-line)# exit
SW1(config)# end
````


---



### Configure SW2 - PAgP Auto

Click **SW2** → **CLI** and enter:

````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup
````



#### Select physical interfaces
````
SW2(config)# interface range fastEthernet 0/1 - 2
SW2(config-if-range)# shutdown
````

#### Configure access mode
````
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 1
````

#### Configure PAgP Auto

````
SW2(config-if-range)# channel-group 1 mode auto
SW2(config-if-range)# exit
````

> **SW2** will respond to the PAgP negotiation initiated by SW1.


#### Configure Port-channel 1
````
SW2(config)# interface port-channel 1
SW2(config-if)# description PAGP_TO_SW1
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

#### Configure console and exit
````
SW2(config)# line console 0
SW2(config-line)# logging synchronous
SW2(config-line)# exit
SW2(config)# end
````

---



After configure above it will show:

<img width="950" height="635" alt="image" src="https://github.com/user-attachments/assets/2cbeea44-27aa-4e36-854a-e7871637c410" />


----



## Part 4: Enable EtherChannel interfaces

Now that both switches have been configured, enable all physical member interfaces.

### On SW1
````
SW1# configure terminal
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# no shutdown
SW1(config-if-range)# end
SW1# write memory
````



### On SW2
````
SW2# configure terminal
SW2(config)# interface range fastEthernet 0/1 - 2
SW2(config-if-range)# no shutdown
SW2(config-if-range)# end
SW2# write memory
````

In this it will allow the switches to complete PAgP negotiation and STP convergence. You can use Fast Forward Time in Packet Tracer.


### How PAgP negotiation works


In this how it work:

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/cc882cc6-a202-4beb-bff1-548c4b42f058" />



---


Now we completed to configure all:


<img width="1917" height="1066" alt="image" src="https://github.com/user-attachments/assets/c0d44828-9a0f-4a6d-bdd1-3d72ce3f16a1" />



---


## Part 5: Verify EtherChannel PAgP And Test Network Connectivity

### Verify SW1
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

1      Po1(SU)           PAgP   Fa0/1(P) Fa0/2(P)
````

### Verify SW2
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

1      Po1(SU)           PAgP   Fa0/1(P) Fa0/2(P)
````




| Output     | Description               | Expected Status |
| ---------- | ------------------------- | --------------- |
| `Po1`      | Port-channel 1            | Created         |
| `S`        | Layer 2 EtherChannel      | Correct         |
| `U`        | Port-channel in use       | UP              |
| `PAgP`     | Negotiation protocol      | Correct         |
| `Fa0/1(P)` | Physical member interface | Bundled         |
| `Fa0/2(P)` | Physical member interface | Bundled         |




### Test PC1 to PC2
On **PC1** → **Desktop** → **Command Prompt**:
````cmd
ping 192.168.1.20
````
**Output:**
````
Pinging 192.168.1.20 with 32 bytes of data:

Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.20:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
````


### Test PC2 to PC1
````cmd
ping 192.168.1.10
````

**Output:**
````
Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=15ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 15ms, Average = 3ms
````



-----



## Sumary Configuration Commands


### SW1 - Full configuration
````
enable
configure terminal
hostname SW1
no ip domain-lookup

interface range fastEthernet 0/1 - 2
shutdown
switchport mode access
switchport access vlan 1
channel-group 1 mode desirable
exit

interface port-channel 1
description PAGP_TO_SW2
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
````


### SW2 - Full configuration

````
enable
configure terminal
hostname SW2
no ip domain-lookup

interface range fastEthernet 0/1 - 2
shutdown
switchport mode access
switchport access vlan 1
channel-group 1 mode auto
exit

interface port-channel 1
description PAGP_TO_SW1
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
````



### Enable interfaces on both switches

After completing both configurations, execute the following on **SW1** and **SW2**:
````
configure terminal
interface range fastEthernet 0/1 - 2
no shutdown
end
write memory
````


### verification commands

````
terminal length 0
show etherchannel summary
show interfaces port-channel 1
show interfaces status
show spanning-tree
show vlan brief
show cdp neighbors
show running-config
````


------



### Configuration command explanation

| Command                                | Description                                                |
| -------------------------------------- | ---------------------------------------------------------- |
| `enable`                               | Enters privileged EXEC mode.                               |
| `configure terminal`                   | Enters global configuration mode.                          |
| `hostname SW1`                         | Configures the switch hostname.                            |
| `no ip domain-lookup`                  | Disables unwanted DNS lookups.                             |
| `interface range fastEthernet 0/1 - 2` | Selects both physical interfaces.                          |
| `switchport mode access`               | Configures access mode.                                    |
| `switchport access vlan 1`             | Assigns interfaces to VLAN 1.                              |
| `channel-group 1 mode desirable`       | Initiates PAgP negotiation.                                |
| `channel-group 1 mode auto`            | Responds to PAgP negotiation.                              |
| `interface port-channel 1`             | Selects the logical interface.                             |
| `description`                          | Adds an interface description.                             |
| `spanning-tree portfast`               | Enables fast forwarding on PC-facing ports.                |
| `shutdown`                             | Disables the interface.                                    |
| `no shutdown`                          | Enables the interface.                                     |
| `logging synchronous`                  | Prevents console messages from interrupting command entry. |
| `end`                                  | Returns to privileged EXEC mode.                           |
| `write memory`                         | Saves the configuration.                                   |



Now we completed all configuration PAgP.

-----
