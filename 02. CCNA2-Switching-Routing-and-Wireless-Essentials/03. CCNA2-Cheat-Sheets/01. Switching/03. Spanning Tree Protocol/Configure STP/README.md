<h1 align="center"> Configure STP </h1>



---



### Network topology


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/a8a18434-698c-4ab4-acff-538b3a174ef3" />





#### Connect all devices

Connect the devices using exactly these interfaces.

| Device A | Interface | Device B | Interface |
| :--- | :--- | :--- | :--- |
| **SW1** | Fa0/1 | **SW2** | Fa0/1 |
| **SW1** | Fa0/2 | **SW3** | Fa0/1 |
| **SW2** | Fa0/2 | **SW3** | Fa0/2 |
| **SW2** | Fa0/3 | **PC1** | FastEthernet0 |
| **SW3** | Fa0/3 | **PC2** | FastEthernet0 |

---

## Configure IP addresses

### PC1

Click **PC1** → **Desktop** → **IP Configuration** → **Static**:
| Field | Value |
| :--- | :--- |
| **IPv4 Address** | ``192.168.1.10`` |
| **Subnet Mask** | ``255.255.255.0`` |
| **Default Gateway** | Leave empty |



### PC2

Click **PC2** → **Desktop** → **IP Configuration** → **Static**:

| Field | Value |
| :--- | :--- |
| **IPv4 Address** | ``192.168.1.20`` |
| **Subnet Mask** | ``255.255.255.0`` |
| **Default Gateway** | Leave empty |



---



## Configure Switch 

### Configure SW1 – Primary Root Bridge

Click **SW1** → **CLI**, then press **Enter**:

<img width="987" height="922" alt="image" src="https://github.com/user-attachments/assets/43fcbe9e-f55a-4d7f-b198-fc5f5c0073b2" />


Then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)#
````

````
SW1(config)# spanning-tree mode pvst
SW1(config)# spanning-tree vlan 1 priority 4096
````


````
SW1(config)# interface range fastEthernet 0/1 - 2
SW1(config-if-range)# switchport mode trunk
SW1(config-if-range)# no shutdown
SW1(config-if-range)# exit
````

````
SW1(config)# end
SW1# write memory
````

| Command                              | Purpose                                                           |
| ------------------------------------ | ----------------------------------------------------------------- |
| `hostname SW1`                       | Changes the switch name to SW1.                                   |
| `spanning-tree mode pvst`            | Enables traditional Cisco PVST+.                                  |
| `spanning-tree vlan 1 priority 4096` | Makes SW1 the preferred Root Bridge for VLAN 1.                   |
| `switchport mode trunk`              | Configures the interface as a trunk port to carry multiple VLANs. |
| `no shutdown`                        | Enables the interface.                                            |
| `write memory`                       | Saves the running configuration to the startup configuration.     |


---



### Configure SW2 – Secondary Root Bridge

Click **SW2** → **CLI**, then press **Enter**.


Then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
````

````
SW2(config)# spanning-tree mode pvst
SW2(config)# spanning-tree vlan 1 priority 8192
````

````
SW2(config)# interface range fastEthernet 0/1 - 2
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# no shutdown
SW2(config-if-range)# exit
````

````
SW2(config)# interface fastEthernet 0/3
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 1
SW2(config-if)# spanning-tree portfast
SW2(config-if)# spanning-tree bpduguard enable
SW2(config-if)# no shutdown
SW2(config-if)# exit
````

````
SW2(config)# end
SW2# write memory
````


Commands:

| Command                                | Purpose                                                                                                               |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `enable`                               | Enters privileged EXEC mode.                                                                                          |
| `configure terminal`                   | Enters global configuration mode.                                                                                     |
| `hostname SW2`                         | Changes the switch name to SW2.                                                                                       |
| `spanning-tree mode pvst`              | Enables Per-VLAN Spanning Tree (PVST+).                                                                               |
| `spanning-tree vlan 1 priority 8192`   | Makes SW2 the preferred backup Root Bridge, assuming SW1 has priority 4096 and other switches have higher priorities. |
| `interface range fastEthernet 0/1 - 2` | Selects Fa0/1 and Fa0/2 simultaneously.                                                                               |
| `switchport mode trunk`                | Allows multiple VLANs to communicate between switches.                                                                |
| `no shutdown`                          | Enables the selected interfaces.                                                                                      |
| `exit`                                 | Returns to the previous configuration mode.                                                                           |
| `interface fastEthernet 0/3`           | Selects interface Fa0/3.                                                                                              |
| `switchport mode access`               | Configures the interface as an access port.                                                                           |
| `switchport access vlan 1`             | Assigns the interface to VLAN 1.                                                                                      |
| `spanning-tree portfast`               | Allows the access port to enter the forwarding state immediately.                                                     |
| `spanning-tree bpduguard enable`       | Disables the port if it receives a BPDU, protecting the STP topology.                                                 |
| `end`                                  | Returns to privileged EXEC mode.                                                                                      |
| `write memory`                         | Saves the running configuration to the startup configuration.                                                         |


---


### Configure SW3 – Normal Switch

Click **SW3** → **CLI**, then press **Enter**.

Then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW3
````

````
SW3(config)# spanning-tree mode pvst
SW3(config)# spanning-tree vlan 1 priority 32768
````

````
SW3(config)# interface range fastEthernet 0/1 - 2
SW3(config-if-range)# switchport mode trunk
SW3(config-if-range)# no shutdown
SW3(config-if-range)# exit
````

````
SW3(config)# interface fastEthernet 0/3
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 1
SW3(config-if)# spanning-tree portfast
SW3(config-if)# spanning-tree bpduguard enable
SW3(config-if)# no shutdown
SW3(config-if)# exit
````

````
SW3(config)# end
SW3# write memory
````



----


### Root Bridge election
STP selects the switch with the lowest Bridge ID.

| Switch | Configured priority | Displayed priority |
| :--- | :--- | :--- |
| **SW1** | 4096 | 4097 |
| **SW2** | 8192 | 8193 |
| **SW3** | 32768 | 32769 |



---




## Verify STP configuration


### Check SW1
````
show spanning-tree
````

Or:
````
show spanning-tree vlan 1
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097
             Address     0050.0FE6.049E
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    4097  (priority 4096 sys-id-ext 1)
             Address     0050.0FE6.049E
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/1            Desg FWD 19        128.1    P2p
````



### Check SW2
````
show spanning-tree vlan 1
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097
             Address     0050.0FE6.049E
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    8193  (priority 8192 sys-id-ext 1)
             Address     00E0.F97D.31BD
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/3            Desg FWD 19        128.3    P2p
````


### Check SW3
````
show spanning-tree vlan 1
````
**Output:**

````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097
             Address     0050.0FE6.049E
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     00E0.8F56.7980
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/3            Desg FWD 19        128.3    P2p
Fa0/1            Root FWD 19        128.1    P2p
````


---


### Test connectivity between PC1 and PC2


#### PC1
**PC1** → **Desktop** → **Command Prompt**, then run:
````cmd
ping 192.168.1.20
````
**Output:**
````cmd
C:\>ping 192.168.1.20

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


#### PC2

````cmd
ping 192.168.1.10
````

**Output:**
````cmd
C:\>ping 192.168.1.10

Pinging 192.168.1.10 with 32 bytes of data:

Reply from 192.168.1.10: bytes=32 time=1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
Reply from 192.168.1.10: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
````


Now we got successful all.


---


### Test STP automatic failover

#### Normal Network

````mermaid
flowchart TD
    SW1["SW1 — Cisco 2960<br/>Root Bridge<br/>Priority: 4096"]
    SW2["SW2 — Cisco 2960<br/>Secondary Root<br/>Priority: 8192"]
    SW3["SW3 — Cisco 2960<br/>Non-Root Bridge<br/>Priority: 32768"]

    PC1["🖥️ PC1"]
    PC2["🖥️ PC2"]

    SW1 ---|"Fa0/1 ↔ Fa0/1<br/>DP ↔ RP · FWD"| SW2
    SW1 ---|"Fa0/2 ↔ Fa0/1<br/>DP ↔ RP · FWD"| SW3
    SW2 -.-|"Fa0/2 ↔ Fa0/2<br/>DP ↔ ALT · BLOCKING"| SW3

    SW2 ---|"Fa0/3 · Access"| PC1
    SW3 ---|"Fa0/3 · Access"| PC2

    classDef root fill:#14532d,stroke:#22c55e,color:#ffffff,stroke-width:2px
    classDef switch fill:#15546b,stroke:#38bdf8,color:#ffffff,stroke-width:2px
    classDef pc fill:#1e293b,stroke:#94a3b8,color:#ffffff

    class SW1 root
    class SW2,SW3 switch
    class PC1,PC2 pc

    linkStyle 0,1,3,4 stroke:#22c55e,stroke-width:3px
    linkStyle 2 stroke:#f59e0b,stroke-width:3px,stroke-dasharray:6 4
````


#### After Link Failure

````mermaid
flowchart TD
    SW1["SW1 — Cisco 2960<br/>Root Bridge<br/>Priority: 4096"]
    SW2["SW2 — Cisco 2960<br/>Secondary Root<br/>Priority: 8192"]
    SW3["SW3 — Cisco 2960<br/>Non-Root Bridge<br/>Priority: 32768"]

    PC1["🖥️ PC1"]
    PC2["🖥️ PC2"]

    SW1 ---|"Fa0/1 ↔ Fa0/1<br/>DP ↔ RP · FWD"| SW2
    SW1 -.-|"Fa0/2 ↔ Fa0/1<br/>LINK FAILURE"| SW3
    SW2 ---|"Fa0/2 ↔ Fa0/2<br/>DP ↔ RP · FORWARDING"| SW3

    SW2 ---|"Fa0/3 · Access"| PC1
    SW3 ---|"Fa0/3 · Access"| PC2

    classDef root fill:#14532d,stroke:#22c55e,color:#ffffff,stroke-width:2px
    classDef switch fill:#15546b,stroke:#38bdf8,color:#ffffff,stroke-width:2px
    classDef pc fill:#1e293b,stroke:#94a3b8,color:#ffffff

    class SW1 root
    class SW2,SW3 switch
    class PC1,PC2 pc

    linkStyle 0,2,3,4 stroke:#22c55e,stroke-width:3px
    linkStyle 1 stroke:#ef4444,stroke-width:3px,stroke-dasharray:6 4
````




#### Shut down the connection between SW1 and SW2


##### On SW1
````
SW1> enable
SW1# configure terminal
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# shutdown
SW1(config-if)# end
````

<img width="863" height="642" alt="image" src="https://github.com/user-attachments/assets/679901c4-dc70-43cf-8054-64c6e14b9d99" />


##### Check SW2
````
SW2> show spanning-tree vlan 1
````

**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    8193
             Address     00E0.F97D.31BD
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    8193  (priority 8192 sys-id-ext 1)
             Address     00E0.F97D.31BD
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/3            Desg FWD 19        128.3    P2p
````

#### Check SW3

````
SW3> show spanning-tree vlan 1
````
**Output:**
````
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097
             Address     0050.0FE6.049E
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     00E0.8F56.7980
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/3            Desg FWD 19        128.3    P2p
Fa0/1            Root FWD 19        128.1    P2p
````


---


#### Restore the original connection

##### On SW1
````
SW1# configure terminal
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# no shutdown
SW1(config-if)# end
````


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/43991603-9d10-4cdf-b0e2-0d20930f4340" />



Now it was restore back.






NOw we completed STP.
