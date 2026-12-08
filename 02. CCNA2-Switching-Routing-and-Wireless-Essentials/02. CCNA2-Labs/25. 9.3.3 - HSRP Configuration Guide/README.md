<h1 align="center"> HSRP Configuration Guide </h1>


---


### Lab Guide

[9.3.3 Packet Tracer - HSRP Configuration Guide.docx](https://github.com/user-attachments/files/36051729/9.3.3.Packet.Tracer.-.HSRP.Configuration.Guide.docx)



---


### Addressing Table


| Device               | Interface | IP Address         | Default Gateway |
| -------------------- | --------- | ------------------ | --------------- |
| R1                   | G0/0      | 10.1.1.1/30        | N/A             |
| R1                   | G0/1      | 192.168.1.1/24     | N/A             |
| R1                   | G0/2      | 10.1.1.9/30        | N/A             |
| R2                   | G0/0      | 10.1.1.2/30        | N/A             |
| R2                   | G0/1      | 10.1.1.5/30        | N/A             |
| R2                   | G0/2      | 10.100.100.1/30    | N/A             |
| R3                   | G0/0      | 192.168.1.3/24     | N/A             |
| R3                   | G0/1      | 10.1.1.6/30        | N/A             |
| R3                   | G0/2      | 10.1.1.10/30       | N/A             |
| I-Net                | G0/1      | 10.100.100.2/30    | N/A             |
| HSRP Virtual Gateway | Virtual   | 192.168.1.254/24   | N/A             |
| S1                   | VLAN 1    | 192.168.1.11/24    | 192.168.1.1     |
| S3                   | VLAN 1    | 192.168.1.13/24    | 192.168.1.3     |
| PC-A                 | NIC       | 192.168.1.101/24   | 192.168.1.1     |
| PC-B                 | NIC       | 192.168.1.103/24   | 192.168.1.3     |
| Web Server           | NIC       | 209.165.200.226/27 | 209.165.100.225 |


> **Note**: The I-Net router is present in the internet cloud and cannot be accessed in this activity.



---


### Objectives
- Configure an HSRP Active Router.
- Configure an HSRP Standby Router.
- Configure a virtual default gateway.
- Verify HSRP operation.


----



## Walkthrough

<img width="1232" height="667" alt="image" src="https://github.com/user-attachments/assets/57841590-bf15-47b0-963a-d4cae39b613f" />


----


### Part 1: Verify Connectivity

Before configuring HSRP, verify that both computers can access the Web Server through their original default gateways.


#### Step 1: Trace the path to the Web Server from PC-A.

Go to **PC-A** → **Desktop** → **Command Prompt**, then enter:
````cmd
tracert 209.165.200.226
````
**Output:**
````
Tracing route to 209.165.200.226 over a maximum of 30 hops: 

  1   0 ms      1 ms      0 ms      192.168.1.1
  2   1 ms      0 ms      0 ms      10.1.1.2
  3   *         0 ms      0 ms      10.100.100.2
  4   *         0 ms      0 ms      209.165.200.226

Trace complete.
````

> So in this it work `PC-A → R1 → R2 → I-Net → Web Server`.


#### Step 2: Trace the path to the Web Server from PC-B.

Go to **PC-B** → **Desktop** → **Command Prompt**:
````cmd<img width="213" height="150" alt="download" src="https://github.com/user-attachments/assets/2f15ca8f-a967-46ae-9360-5575e235a7c6" />

tracert 209.165.200.226
````
**Output:**
````
Tracing route to 209.165.200.226 over a maximum of 30 hops: 

  1   0 ms      0 ms      1 ms      192.168.1.3
  2   *         *         0 ms      10.1.1.2
  3   0 ms      10 ms     0 ms      10.100.100.2
  4   0 ms      0 ms      0 ms      209.165.200.226

Trace complete.
````

> So in this it work `PC-B → R1 → R2 → I-Net → Web Server`.


#### Step 3: Observe the network behavior when R3 becomes unavailable

##### Disconnect R3 from S3

Select the **Delete** tool in Packet Tracer and delete only the cable between **R3** and **S3**.

<img width="1160" height="642" alt="image" src="https://github.com/user-attachments/assets/b9097287-85b5-4fda-958a-e99e2cf73fca" />


<img width="1145" height="631" alt="image" src="https://github.com/user-attachments/assets/f3cce509-4fbe-4cb4-a597-437f8dfb2825" />


Alternatively, for an easier reversible test, shut down **R3**'s LAN interface.
````
R3> enable
R3# configure terminal
R3(config)# interface gigabitEthernet 0/0
R3(config-if)# shutdown
R3(config-if)# end
````


##### Test connectivity from PC-B
````cmd
tracert 209.165.200.226
ping 209.165.200.226
````
**Output:**
````
Tracing route to 209.165.200.226 over a maximum of 30 hops: 

  1   *         *         *         Request timed out.
  2   *         *         *         Request timed out.
  3   *         *         *         Request timed out.
  4   *         *         *         Request timed out.
  5   *         *         *         Request timed out.
````

Now it show `Request timed out`.



##### Compare the results

**Normal network**:

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/e01e2eba-18f1-491e-afa0-26713306f520" />


**R3 LAN Failure:**

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/969125fd-b4d4-40e4-a55a-d8cf2151c823" />


> PC-B loses connectivity to the Web Server because its default gateway, R3, is unavailable on the LAN. Without HSRP, the computer cannot automatically use R1 as its replacement gateway.



##### Restore the connection

If we deleted the cable, reconnect it using **Copper Straight-Through**.

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| S3     | Gi0/2     | R3          | Gi0/0     |


> **Note**: In this I ready delete cable, then I conect it back:

<img width="1126" height="625" alt="image" src="https://github.com/user-attachments/assets/e11e3464-45da-46b4-a2d1-ce98b3ba604f" />


<img width="1117" height="591" alt="image" src="https://github.com/user-attachments/assets/e251476f-e30e-45c0-888f-04e3a5086f28" />



If we used the `shutdown` command instead, restore the interface:

```
R3# configure terminal
R3(config)# interface gigabitEthernet 0/0
R3(config-if)# no shutdown
R3(config-if)# end
```




##### Verify connectivity again.
On **PC-B**:
````cmd
ping 209.165.200.226
tracert 209.165.200.226
````
**Output:**
````
Pinging 209.165.200.226 with 32 bytes of data:

Reply from 209.165.200.226: bytes=32 time<1ms TTL=125
Reply from 209.165.200.226: bytes=32 time<1ms TTL=125
Reply from 209.165.200.226: bytes=32 time<1ms TTL=125
Reply from 209.165.200.226: bytes=32 time<1ms TTL=125

Ping statistics for 209.165.200.226:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
````

Now the connectivity was return after the interface becomes operational.

-------------


### Part 2: Configure HSRP Active and Standby Routers


#### Step 1: Configure HSRP on R1

**R1** will become the preferred active router because its HSRP priority will be higher than **R3**'s priority.


**Select the LAN interface on R1**:
````
R1> enable
R1# configure terminal
R1(config)# interface gigabitEthernet 0/1
````


**Configure HSRP Version 2**:
````
R1(config-if)# standby version 2
````

**Configure the HSRP virtual IP address**:
````
R1(config-if)# standby 1 ip 192.168.1.254
````

**Configure HSRP priority**:
````
R1(config-if)# standby 1 priority 150
````

> HSRP uses a higher priority value to determine the preferred active router.


**Enable HSRP preemption**:
````
R1(config-if)# standby 1 preempt
R1(config-if)# exit
R1(config)# end
R1# write memory
````

> Preemption allows R1 to reclaim the Active role after recovering from a failure.


---


#### Step 2: Configure HSRP on R3.
> R3 will operate as the Standby Router and take over the virtual gateway if R1 becomes unavailable.


**Select the LAN interface on R3**:
````
R3> enable
R3# configure terminal
R3(config)# interface gigabitEthernet 0/0
````


**Configure HSRP version and virtual IP address**:
````
R3(config-if)# standby version 2
R3(config-if)# standby 1 ip 192.168.1.254
R3(config-if)# exit
R3(config)# end
R3# write memory
````


---


#### Step 3: Verify HSRP Configuration.


##### Verify HSRP on R1 and R3
On **R1**:
````
R1# show standby
````
**Output:**
````
GigabitEthernet0/1 - Group 1 (version 2)
  State is Active
    6 state changes, last state change 00:25:59
  Virtual IP address is 192.168.1.254
  Active virtual MAC address is 0000.0C9F.F001
    Local virtual MAC address is 0000.0C9F.F001 (v2 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 2.645 secs
  Preemption enabled
  Active router is local
  Standby router is unknown
  Priority 150 (configured 150)
  Group name is hsrp-Gig0/1-1 (default)
````



On **R3**:
````
R3# show standby
````
**Output:**
````
GigabitEthernet0/0 - Group 1 (version 2)
  State is Standby
    5 state changes, last state change 00:26:43
  Virtual IP address is 192.168.1.254
  Active virtual MAC address is 0000.0C9F.F001
    Local virtual MAC address is 0000.0C9F.F001 (v2 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 1.063 secs
  Preemption disabled
  Active router is 192.168.1.1
  Standby router is local
  Priority 100 (default 100)
  Group name is hsrp-Gig0/0-1 (default)
````

##### Verify the HSRP summary:

On **R1**:
````
R1# show standby brief
````
**Output:**
````
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig0/1      1    150 P Active   local           192.168.1.3     192.168.1.254
````

On **R2**:
````
R3# show standby brief
````

**Output:**
````
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig0/0      1    100   Standby  192.168.1.1     local           192.168.1.254 
````


##### Change the default gateway address for PC-A, PC-B, S1 and S3.


**Configure PC-A**:

Go to **PC-A** → **Desktop** → **IP Configuration** → **Static**:

| Field | Value |
| :--- | :--- |
| **IPv4 Address** | ``192.168.1.101`` |
| **Subnet Mask** | ``255.255.255.0`` |
| **Default Gateway** | ``192.168.1.254`` |


<img width="975" height="677" alt="image" src="https://github.com/user-attachments/assets/600fe116-3754-4712-8979-c6b54b10f876" />



**Configure PC-B**

Go to **PC-B** → **Desktop** → **IP Configuration** → **Static**:


| Field | Value |
| :--- | :--- |
| **IPv4 Address** | ``192.168.1.103`` |
| **Subnet Mask** | ``255.255.255.0`` |
| **Default Gateway** | ``192.168.1.254`` |

<img width="980" height="733" alt="image" src="https://github.com/user-attachments/assets/015e925d-3c29-4c4e-a578-0aca6f3a5ede" />


> **Note**: In this it may auto.


**Configure S1 default gateway**:
````
S1> enable
S1# configure terminal
S1(config)# ip default-gateway 192.168.1.254
S1(config)# end
S1# write memory
````



**Configure S3 default gateway**:
````
S3> enable
S3# configure terminal
S3(config)# ip default-gateway 192.168.1.254
S3(config)# end
S3# write memory
````




##### Verify the new default gateway.
On **PC-A** and **PC-B**:
````cmd
ipconfig /all
ping 192.168.1.254
ping 209.165.200.226
tracert 209.165.200.226
````

**Output:**
````
Pinging 192.168.1.254 with 32 bytes of data:

Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255
Reply from 192.168.1.254: bytes=32 time<1ms TTL=255

Ping statistics for 192.168.1.254:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
````

-------



### Part 3: Observe HSRP Operation


#### Step 1: Make the active router become unavailable.


First, establish the normal traffic path before disconnecting **R1**.


On **PC-B**:
````cmd
tracert 209.165.200.226
````
**Output:**
````

Tracing route to 209.165.200.226 over a maximum of 30 hops: 

  1   *         0 ms      0 ms      192.168.1.3
  2   0 ms      1 ms      0 ms      10.1.1.2
  3   1 ms      0 ms      1 ms      10.100.100.2
  4   0 ms      0 ms      0 ms      209.165.200.226

Trace complete.
````

> In this it mean `PC-B → R1 → R2 → I-Net → Web Server`.

#### Step 2: Break the link to R1.

**Disconnect R1 from S1**:

Use the Delete tool to remove the cable between **R1** and **S1**.

<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/cc02a6f4-adb9-4b11-b9b9-ccb6a4f892b1" />

> Or in this we can use only command.

Alternatively, use the **CLI** method below.

On **R1**:
````
R1# configure terminal
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# shutdown
R1(config-if)# end
````


<img width="1141" height="572" alt="image" src="https://github.com/user-attachments/assets/46a036b4-e77c-4638-a57a-4cb8f63ad6a5" />


Now it shwo this after we shutdown it.


**Immediately test connectivity on PC-B**:
````cmd
tracert 209.165.200.226
ping 209.165.200.226
````

> Some packets may time out while HSRP detects the failure and changes the active router.


**Verify HSRP on R3**:
````
R3# show standby brief
R3# show standby
````
**Output:**
````

                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig0/0      1    100   Active   local           unknown         192.168.1.254
````



---



#### Step 3: Restore the link to R1.

Restore the physical connection.
Reconnect the original cable between R1 and S1 if we deleted it.

> **Note**: In above I used commadn to shutdown it, so I want to reconnect it back.


If we used the CLI method:
````
R1# configure terminal
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# no shutdown
R1(config-if)# end
````

<img width="1192" height="661" alt="image" src="https://github.com/user-attachments/assets/47894310-2e64-4aa0-bbfb-d2f59d77cff5" />


Now it working all.

**Verify HSRP status again**:

On **R1**:
````
R1# show standby brief
````

On **R3**:
````
R3# show standby brief
````




**Verify the traffic path**:

On **PC-B**:
````cmd
tracert 209.165.200.226
````

**Output:**
````
Tracing route to 209.165.200.226 over a maximum of 30 hops: 

  1   0 ms      0 ms      0 ms      192.168.1.3
  2   *         0 ms      11 ms     10.1.1.2
  3   0 ms      0 ms      0 ms      10.100.100.2
  4   0 ms      11 ms     11 ms     209.165.200.226

Trace complete.
````

````cmd
ping 209.165.200.226
````
**Output:**
````
Pinging 209.165.200.226 with 32 bytes of data:

Reply from 209.165.200.226: bytes=32 time<1ms TTL=125
Reply from 209.165.200.226: bytes=32 time=1ms TTL=125
Reply from 209.165.200.226: bytes=32 time<1ms TTL=125
Reply from 209.165.200.226: bytes=32 time<1ms TTL=125

Ping statistics for 209.165.200.226:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
````


Now we completed to config and testing.

-----


### HSRP Failover Process 

````mermaid
sequenceDiagram
    participant PC as PC-A / PC-B
    participant R1 as R1 - Active
    participant R3 as R3 - Standby

    Note over PC: Default Gateway 192.168.1.254

    R1->>R3: HSRP Hello
    PC->>R1: Gateway Traffic

    Note over R1: LAN Interface Failure

    Note over R3: Active Router Hold Timer Expires

    R3->>R3: Become Active
    PC->>R3: Gateway Traffic

    Note over PC,R3: Same Virtual IP and MAC

    Note over R1: Interface Restored

    R1->>R3: HSRP Coup - Higher Priority
    R3->>R1: Resign Active Role

    Note over R1: Active Router
    Note over R3: Standby Router

    PC->>R1: Gateway Traffic
````



----


#### Now we completed to configure HSRP:

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/08690d4f-4bc1-4aba-a319-da472f113ca6" />



Now we got full score.

--------
