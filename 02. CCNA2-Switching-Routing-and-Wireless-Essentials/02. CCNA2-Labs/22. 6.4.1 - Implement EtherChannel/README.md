<h1 align="center"> 6.4.1 - Implement EtherChannel </h1> 


---


### Lab Guide


---


### Background
We have been assigned the task of designing an EtherChannel implementation for a company that wants to improve the performance of their switch trunk links. We will try several different ways of implementing the EtherChannel links in order to evaluate which is the best for the company. You will build the topology, configure trunk ports, and implement LACP and PAgP EtherChannels.


----


## Walkthrough


### Part 1: Build the network.


#### Step 1: Obtain the devices that are required.



**Network Topology:**

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/f573888c-9c4c-4444-93af-31fbbfdfff13" />


**Port Channel Table**:

| Port-channel | Devices   | Interfaces on Both Ends | Protocol |
| ------------ | --------- | ----------------------- | -------- |
| 1            | SWA ↔ SWB | Gi0/1, Gi0/2            | PAgP     |
| 2            | SWA ↔ SWC | Fa0/21, Fa0/22          | LACP     |
| 3            | SWB ↔ SWC | Fa0/23, Fa0/24          | LACP     |

**Device Configuration Table**:

| Device | Group | Interfaces | Mode      |
| ------ | ----- | ---------- | --------- |
| SWA    | 1     | Gi0/1–2    | Desirable |
| SWA    | 2     | Fa0/21–22  | Active    |
| SWB    | 1     | Gi0/1–2    | Desirable |
| SWB    | 3     | Fa0/23–24  | Passive   |
| SWC    | 2     | Fa0/21–22  | Active    |
| SWC    | 3     | Fa0/23–24  | Active    |



**Prepare the required equipment**

| Device         | Model or Type           | Quantity |
| -------------- | ----------------------- | -------- |
| Switch         | Cisco 2960-24TT         | 3        |
| Ethernet cable | Copper Straight-Through | 6        |


**Connect the devices:**

| Source | Interface | Destination | Interface | Port-channel |
| ------ | --------- | ----------- | --------- | ------------ |
| SWA    | `Gi0/1`   | SWB         | `Gi0/1`   | `Po1`        |
| SWA    | `Gi0/2`   | SWB         | `Gi0/2`   | `Po1`        |
| SWA    | `Fa0/21`  | SWC         | `Fa0/21`  | `Po2`        |
| SWA    | `Fa0/22`  | SWC         | `Fa0/22`  | `Po2`        |
| SWB    | `Fa0/23`  | SWC         | `Fa0/23`  | `Po3`        |
| SWB    | `Fa0/24`  | SWC         | `Fa0/24`  | `Po3`        |


<img width="1047" height="657" alt="image" src="https://github.com/user-attachments/assets/4befa7b9-43ac-4573-b201-dadadbf27f16" />


Now we completed to build it.


----




























