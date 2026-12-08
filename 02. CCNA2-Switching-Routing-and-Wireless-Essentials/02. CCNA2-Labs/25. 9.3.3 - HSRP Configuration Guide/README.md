<h1 align="center"> HSRP Configuration Guide </h1>


---


### Lab Guide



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


#### Step 2: Trace the path to the Web Server from PC-B.

Go to **PC-B** → **Desktop** → **Command Prompt**:
````cmd<img width="213" height="150" alt="download" src="https://github.com/user-attachments/assets/2f15ca8f-a967-46ae-9360-5575e235a7c6" />

tracert 209.165.200.226
````




#### Step 3: Observe the network behavior when R3 becomes unavailable

##### Disconnect R3 from S3

Select the **Delete** tool in Packet Tracer and delete only the cable between R3 and S3.

Alternatively, for an easier reversible test, shut down R3's LAN interface.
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



##### Compare the results

**Normal network**:

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/e01e2eba-18f1-491e-afa0-26713306f520" />


**R3 LAN Failure:**

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/969125fd-b4d4-40e4-a55a-d8cf2151c823" />


> PC-B loses connectivity to the Web Server because its default gateway, R3, is unavailable on the LAN. Without HSRP, the computer cannot automatically use R1 as its replacement gateway.



##### Restore the connection

If you deleted the cable, reconnect it using **Copper Straight-Through**.

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| S3     | Gi0/2     | R3          | Gi0/0     |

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



-------------













































