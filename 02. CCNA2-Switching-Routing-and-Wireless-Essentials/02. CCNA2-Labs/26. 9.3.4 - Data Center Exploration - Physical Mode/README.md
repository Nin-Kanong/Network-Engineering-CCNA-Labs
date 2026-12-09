<h1 align="center"> 9.3.4 - Data Center Exploration - Physical Mode </h1>



---

### Lab Guide



---


### Objectives
- **Part 1**: Explore the Characteristics of a Small Data Center.
- **Part 2**: Create a Plan for Expanding the Current Data Center.
- **Part 3**: Configure the Data Center Devices to Expand the Capacity.


---


### Data Center Architecture


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/0bbcc2a4-5f81-4041-96df-1bafa0e8990a" />


| Location | Function |
| :--- | :--- |
| **Winnipeg** | Branch Office |
| **Toronto** | Data Center 1 (DC1) |
| **Seattle** | Data Center 2 (DC2) |
| **Rack_0** | Master switches, routers and existing equipment |
| **Rack_1–4** | Existing server racks |
| **Rack_5** | New equipment installation |


---


## Walkthrough 

<img width="1237" height="662" alt="image" src="https://github.com/user-attachments/assets/0f927b4a-3af0-488c-b8db-0766c3c3a706" />


---


### Part 1: Explore the Characteristics of a Small Data Center


#### Step 1: Explore the physical layout of the data centers.

How is the Branch Office physically connected to the data centers?


In this navigate to: **Winnipeg** → **Branch Office** → **Branch Office**:

<img width="1230" height="652" alt="image" src="https://github.com/user-attachments/assets/5375677d-670c-4890-8b67-eba3e7bc5dfc" />


<img width="1246" height="695" alt="image" src="https://github.com/user-attachments/assets/b03f467f-975d-4a06-b182-3ed41e84b83e" />


<img width="1257" height="726" alt="image" src="https://github.com/user-attachments/assets/870cd9ad-a152-4131-954f-723c28dd82dd" />


<img width="1262" height="871" alt="image" src="https://github.com/user-attachments/assets/7aa2cb3f-76d5-4579-9738-a77f66c407de" />


Now we see:

| Source      | Interface | Destination | Interface |
| ----------- | --------- | ----------- | --------- |
| Edge_Router | `Fa2/0`   | DC1A_Router | `Fa5/0`   |
| Edge_Router | `Fa3/0`   | DC2A_Router | `Fa5/0`   |


Open **Edge_Router** → **CLI**:

<img width="1251" height="852" alt="image" src="https://github.com/user-attachments/assets/8364ed50-0c22-48ae-aee0-199b4b49ce80" />


````
Edge_Router> enable
Edge_Router# show ip route
Edge_Router# show running-config
````



- **How is Data Center 1 connected to Data Center 2?**

**Answer**: Through redundant fiber-optic connections between the data center routers.

| Toronto     | Seattle     |
| ----------- | ----------- |
| DC1A_Router | DC2A_Router |
| DC1B_Router | DC2B_Router |

- **How are the devices in Data Center 1 physically organized?**

**Answer**: Devices are installed in standardized equipment racks containing switches, routers and servers. Rack_0 contains the central networking equipment, while the other racks contain server equipment and access switches.


- **Does the Data Center 2 equipment layout differ from Data Center 1?**

**Answer**: No. Both data centers follow the same general equipment organization and redundancy design.


- **Why is the physical organization of the data center devices important?**

**Answer**: An organized physical layout simplifies cable management, maintenance, troubleshooting, equipment replacement and future expansion.



---



#### Step 2: Explore the naming and addressing conventions in both Data Center 1 and Data Center 2.


**How are the devices named in the data centers?**

Device names identify their location, rack number and function:

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/ea373456-89ed-4e33-8dde-f0777d7b47d1" />





