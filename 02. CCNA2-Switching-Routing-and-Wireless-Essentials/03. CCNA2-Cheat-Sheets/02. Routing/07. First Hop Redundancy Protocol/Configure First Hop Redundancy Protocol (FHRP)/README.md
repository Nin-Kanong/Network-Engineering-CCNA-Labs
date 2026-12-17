<h1 align="center"> Configure First Hop Redundancy Protocol (FHRP) </h1>


---

## **Devices to Add in Packet Tracer**

| **Device** | **Model**     | **Name** | **Quantity** |
| ---------- | ------------- | -------- | ------------ |
| Router     | Cisco 2911    | Router0  | 1            |
| Router     | Cisco 2911    | Router1  | 1            |
| Switch     | Cisco 2950-24 | Switch0  | 1            |
| Switch     | Cisco 2950-24 | Switch1  | 1            |
| Laptop     | Laptop-PT     | Laptop0  | 1            |
| Laptop     | Laptop-PT     | Laptop1  | 1            |
| **Total**  |               |          | **6**        |


---


## Topology and cable connections
<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/2e055a97-2820-4015-b64c-f155b2d523d3" />



## **Ethernet Cable Connection Table**

**Cable Type:** Copper Straight-Through

| **No.**   | **Source** | **Port** | **Destination** | **Port** | **Cable Type**          |
| --------- | ---------- | -------- | --------------- | -------- | ----------------------- |
| 1         | Router0    | G0/0     | Switch0         | Fa0/1    | Copper Straight-Through |
| 2         | Router1    | G0/0     | Switch0         | Fa0/2    | Copper Straight-Through |
| 3         | Router0    | G0/1     | Switch1         | Fa0/2    | Copper Straight-Through |
| 4         | Router1    | G0/1     | Switch1         | Fa0/1    | Copper Straight-Through |
| 5         | Laptop0    | Fa0      | Switch0         | Fa0/3    | Copper Straight-Through |
| 6         | Laptop1    | Fa0      | Switch1         | Fa0/3    | Copper Straight-Through |
| **Total** |            |          |                 |          | **6 Cables**            |































