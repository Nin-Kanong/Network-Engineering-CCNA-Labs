<h1 align="center"> Configure SLAAC and DHCPv6 on Router </h1>



---



---


### Network Topology


<img width="1160" height="904" alt="image" src="https://github.com/user-attachments/assets/2d990db6-b273-4483-87fa-612cf6c24da3" />



---



| Category                   | Device         | Quantity | Purpose                 |
| -------------------------- | -------------- | -------- | ----------------------- |
| Network Devices → Routers  | Cisco ISR 4321 | 1        | IPv6 routing and DHCPv6 |
| Network Devices → Switches | 2960           | 2        | Connect PCs             |
| End Devices                | PC-PT          | 4        | Test IPv6 addressing    |


----



### **Connect all devices using cables**

Use these consistent device names throughout your Packet Tracer lab.

| No. | First Device     | Interface | Second Device    | Interface | Cable Type              |
| --- | ---------------- | --------- | ---------------- | --------- | ----------------------- |
| 1   | R1               | G0/0/0    | Switch-Stateless | G0/1      | Copper Cross-Over       |
| 2   | R1               | G0/0/1    | Switch-Stateful  | G0/1      | Copper Cross-Over       |
| 3   | Switch-Stateless | Fa0/1     | PC1              | Fa0       | Copper Straight-Through |
| 4   | Switch-Stateless | Fa0/2     | PC2              | Fa0       | Copper Straight-Through |
| 5   | Switch-Stateful  | Fa0/1     | PC3              | Fa0       | Copper Straight-Through |
| 6   | Switch-Stateful  | Fa0/2     | PC4              | Fa0       | Copper Straight-Through |

#### **Final device names**

| Original Name | New Device Name  |
| ------------- | ---------------- |
| Router0       | R1               |
| Switch0       | Switch-Stateless |
| Switch1       | Switch-Stateful  |
| PC0           | PC1              |
| PC1           | PC2              |
| PC2           | PC3              |
| PC3           | PC4              |

**Note:** The new names are consistent with your topology: PC1 and PC2 belong to the Stateless LAN; PC3 and PC4 belong to the Stateful LAN.




### Final Topology

<img width="1407" height="696" alt="image" src="https://github.com/user-attachments/assets/b6628449-a20d-4abd-92d9-0906dc823ef1" />




------
















































