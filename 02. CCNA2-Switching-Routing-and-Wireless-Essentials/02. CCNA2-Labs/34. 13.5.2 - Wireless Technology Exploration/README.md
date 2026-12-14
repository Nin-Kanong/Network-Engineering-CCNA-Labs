<h1 align="center"> 13.5.2 - Wireless Technology Exploration </h1>



----



### Lab Guide



---


### Addressing Table



#### **1. Corporate Office**

| Device           | Interface | IP Address     | Subnet Mask       | Default Gateway |
| ---------------- | --------- | -------------- | ----------------- | --------------- |
| Corporate Router | G1/0      | `192.168.1.1`  | `255.255.255.0`   | N/A             |
| R1               | G2/0      | `192.168.4.1`  | `255.255.255.252` | N/A             |
| R1               | G3/0      | `192.168.3.1`  | `255.255.255.252` | N/A             |
| Corporate Server | Fa0       | `192.168.1.10` | `255.255.255.0`   | `192.168.1.1`   |
| Corporate WLC    | G2        | `192.168.1.50` | `255.255.255.0`   | `192.168.1.1`   |
| LAP-C1 to C6     | G0        | DHCP           | N/A               | N/A             |
| Laptop           | Fa0       | DHCP           | N/A               | N/A             |

#### **2. Branch Office**

| Device        | Interface | IP Address     | Subnet Mask       | Default Gateway |
| ------------- | --------- | -------------- | ----------------- | --------------- |
| Branch Router | G0/0      | `192.168.2.1`  | `255.255.255.0`   | N/A             |
| Branch Router | G2/0      | `192.168.4.2`  | `255.255.255.252` | N/A             |
| Branch Server | Fa0       | `192.168.2.10` | `255.255.255.0`   | `192.168.2.1`   |
| Branch WLC    | G2        | `192.168.2.50` | `255.255.255.0`   | `192.168.2.1`   |
| LAP-B1 to B6  | G0        | DHCP           | N/A               | `192.168.2.1`   |

#### **3. Central Office (CO)**

| Device          | Interface        | IP Address    | Subnet Mask       | Default Gateway |
| --------------- | ---------------- | ------------- | ----------------- | --------------- |
| CO Server       | N/A              | `192.168.5.2` | `255.255.255.252` | `192.168.5.1`   |
| Cellular        | N/A              | `172.16.1.1`  | `255.255.255.0`   | N/A             |
| CO Router       | G0/0             | `192.168.5.1` | `255.255.255.252` | N/A             |
| CO Router       | G1/0             | `192.168.6.1` | `255.255.255.252` | N/A             |
| CO Router       | G3/0             | `192.168.3.2` | `255.255.255.252` | N/A             |
| Cell Towers 0–5 | Coaxial 0–2, 4–5 | N/A           | N/A               | N/A             |


----


### Objectives

Part 1: Explore the Wireless Network

Part 2: Add Wi-Fi Connectivity to a Boardroom

Part 3: Add Wireless Connectivity to a Coffee Shop in a Cellular Dead Zone

Part 4: Add Wireless Connectivity to a Home Office


---



## Walkthrough

<img width="1241" height="710" alt="image" src="https://github.com/user-attachments/assets/e701290d-6df8-4b89-bec9-45a00486bcb9" />



----


### Part 1: Explore the Wireless Network


#### Step 1: Explore the topology

Navigate using Physical mode: **Home City** → **Corporate Office / Branch Office / Central Office / Home Office / Coffee Shop**

<img width="1246" height="712" alt="image" src="https://github.com/user-attachments/assets/c4ad0a8c-5a19-4635-ac65-a7331c40f12f" />



**How are the four offices connected, and what type of cables connect them?**

- Corporate Office ↔ Branch Office: Fiber-optic cable.
- Corporate Office ↔ Central Office: Fiber-optic cable.
- Home Office: Initially unconnected.
- Coffee Shop: Initially has no cellular service.

**How are the LWAPs connected to the network?**

> The Lightweight Wireless Access Points (LWAPs) use copper Ethernet cables to connect through a network switch to the Wireless LAN Controller (WLC).


**How are the cell towers connected to the Central Office Server?**

> They use coaxial cables.

**What physical connections are used between Smartphone1 and the Corporate Office Server?**

> The communication path is:

````mermaid
flowchart TD
    A["Smartphone1"] 
    B["Cellular Wireless Connection"]
    C["Cell Tower"]
    D["Coaxial Cable"]
    E["Central Office"]
    F["Central Office Server Connection"]
    G["Fiber-Optic Backbone"]
    H["Corporate Office Server"]
    I["IP Address: 192.168.1.10"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
````

---



#### Step 2: Verify connectivity

##### Corporate Office laptop

Click on **Corporate Office** → **Corporate Office Wiring Closet** → **Laptop**:

<img width="1232" height="697" alt="image" src="https://github.com/user-attachments/assets/86efc6d4-e33b-493a-9e83-75ea21128822" />


<img width="1165" height="722" alt="image" src="https://github.com/user-attachments/assets/52c0c959-ee8c-4c17-9f42-0f2922299a6b" />


<img width="1251" height="857" alt="image" src="https://github.com/user-attachments/assets/0949d512-d626-4ee0-9b15-97bb28b4b00f" />



Then open **Desktop** → **Command Prompt**, then enter:
````cmd
ping 192.168.2.10
ping 192.168.5.2
````
<img width="667" height="638" alt="image" src="https://github.com/user-attachments/assets/024b402f-90f2-4d58-a7cb-e139f08db51f" />


----



### Part 2: Add Wi-Fi Connectivity to a Boardroom

The goal is to install an additional lightweight access point called LAP-B6 to provide wireless coverage in the Branch Office boardroom.

#### Step 1: Install a new LAP-PT device to provide coverage for the new boardroom

<img width="1236" height="707" alt="image" src="https://github.com/user-attachments/assets/66d36417-ee0b-4fbd-a772-20ce464fe555" />





















































