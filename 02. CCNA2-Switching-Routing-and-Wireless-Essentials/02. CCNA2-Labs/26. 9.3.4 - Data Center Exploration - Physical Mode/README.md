<h1 align="center"> 9.3.4 - Data Center Exploration - Physical Mode </h1>



---

### Lab Guide

[9.3.4 Packet Tracer - Data Center Exploration - Physical Mode.docx](https://github.com/user-attachments/files/36154922/9.3.4.Packet.Tracer.-.Data.Center.Exploration.-.Physical.Mode.docx)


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

<img width="1242" height="717" alt="image" src="https://github.com/user-attachments/assets/078f070f-973e-4fbf-a2ef-f1dc84f7f80d" />


<img width="1235" height="707" alt="image" src="https://github.com/user-attachments/assets/c0f2e349-b743-46ff-a2c0-e4c1b0bb80b6" />


<img width="1252" height="716" alt="image" src="https://github.com/user-attachments/assets/3652c933-0910-4209-bcae-3eb45c605194" />


<img width="1261" height="860" alt="image" src="https://github.com/user-attachments/assets/fd40d3b8-f05a-4fba-9427-395b7fddac78" />



**Answer**: Through redundant fiber-optic connections between the data center routers.

| Toronto     | Seattle     |
| ----------- | ----------- |
| DC1A_Router | DC2A_Router |
| DC1B_Router | DC2B_Router |


**How are the devices in Data Center 1 physically organized?**

- **Answer**: Devices are installed in standardized equipment racks containing switches, routers and servers. Rack_0 contains the central networking equipment, while the other racks contain server equipment and access switches.


**Does the Data Center 2 equipment layout differ from Data Center 1?**

- **Answer**: No. Both data centers follow the same general equipment organization and redundancy design.



**Why is the physical organization of the data center devices important?**

- **Answer**: An organized physical layout simplifies cable management, maintenance, troubleshooting, equipment replacement and future expansion.



---



#### Step 2: Explore the naming and addressing conventions in both Data Center 1 and Data Center 2.


**How are the devices named in the data centers?**

Device names identify their location, rack number and function:

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/ea373456-89ed-4e33-8dde-f0777d7b47d1" />


| Device Name     | Meaning                         |
| --------------- | ------------------------------- |
| `DC1-R5S1`      | Data Center 1, Rack 5, Server 1 |
| `DC1-R5S6`      | Data Center 1, Rack 5, Server 6 |
| `DC1R5_SwitchA` | Data Center 1, Rack 5, Switch A |
| `DC1R5_SwitchB` | Data Center 1, Rack 5, Switch B |
| `DC2-R5S1`      | Data Center 2, Rack 5, Server 1 |

---



#### Step 3: Explore data center redundant Layer 2 technology.


##### Examine the switches in Rack_0.
Navigate to **Toronto** → **Data Center 1** → **Data Center 1 Server Room** → **Rack_0**:

Open the **CLI** of:
- **DC1 R0 Switch A**
- **DC1 R0 Switch B**



**On DC1 R0 Switch A:**

<img width="1261" height="862" alt="image" src="https://github.com/user-attachments/assets/6ba963ac-9196-4373-8ceb-f8dab34664bf" />

Then type:
````
DC1R0_SwitchA> enable
DC1R0_SwitchA# show etherchannel summary
DC1R0_SwitchA# show etherchannel
DC1R0_SwitchA# show interfaces port-channel 1
DC1R0_SwitchA# show interfaces trunk
````





**On DC1 R0 Switch B:**
````
DC1R0_SwitchB> enable
DC1R0_SwitchB# show etherchannel summary
DC1R0_SwitchB# show etherchannel
DC1R0_SwitchB# show interfaces port-channel 1
DC1R0_SwitchB# show interfaces trunk
````

In this we can check and can identify with our question below.


**What technology is used to provide redundancy and stability?**

- **Answer**: EtherChannel using LACP (Link Aggregation Control Protocol).



**What is the purpose of this technology?**

- **Answer**: EtherChannel combines multiple physical Ethernet connections into one logical interface to increase aggregate bandwidth and provide link redundancy.



**What is the total bandwidth over Port-channel1?**

- **Answer**: 200 Mbps aggregate bandwidth.

<img width="662" height="437" alt="image" src="https://github.com/user-attachments/assets/e235ad0a-86d8-4d60-b80f-8e416670e97e" />



**What will happen if FastEthernet 0/1 on DC1 R0 Switch A fails?**

- **Answer**: Port-channel1 should remain operational through FastEthernet0/2. The aggregate capacity will decrease to 100 Mbps.

EtherChannel redundancy demonstration:

**Fa0/1 operational:**

<img width="300" height="137" alt="download" src="https://github.com/user-attachments/assets/0ebbea90-0235-4742-8769-c50d5a5f400b" />



**Fa0/2 operational:**

<img width="300" height="137" alt="download" src="https://github.com/user-attachments/assets/eac579c6-270b-4d77-981c-65d587cc2b5c" />




----




#### Step 4: Explore data center redundant Layer 3 technology


**Examine DC1A_Router and DC1B_Router:**

Open the **CLI** of both routers in **Rack_0**:

On DC1A_Router:
````
DC1A_Router> enable
DC1A_Router# show standby
DC1A_Router# show standby brief
DC1A_Router# show ip interface brief
````

<img width="1261" height="866" alt="image" src="https://github.com/user-attachments/assets/d8569d14-148f-445e-85c4-def822c290ca" />


<img width="686" height="606" alt="image" src="https://github.com/user-attachments/assets/1f54f06e-6912-4812-ad53-fed8374dd7ec" />


On **DC1B_Router**:
````
DC1B_Router> enable
DC1B_Router# show standby
DC1B_Router# show standby brief
DC1B_Router# show ip interface brief
````


**What technology is used to provide redundancy and stability?**

- **Answer**: HSRP (Hot Standby Router Protocol).


**What is the purpose of this technology?**

- **Answer**: HSRP provides a redundant virtual default gateway. If the active router becomes unavailable, the standby router can assume its role.


**Which router and interface will be used as the default gateway for the 172.16.0.0/16 network and why?**

- **Answer**: DC1A_Router, FastEthernet0/0, because its HSRP priority of 100 is higher than DC1B_Router's priority of 50. Virtual gateway: ``172.16.0.254``.



**Which router and interface will be used as the default gateway for the 10.16.0.0/16 network and why?**

- **Answer**: DC1B_Router, FastEthernet1/0, because its HSRP priority of 100 is higher than DC1A_Router's priority of 50. Virtual gateway: 10.16.0.254



-----


### Part 2: Create a Plan for Expanding the Current Data Center

#### Step 1: Determine what equipment is required to add one new rack of equipment to both Data Center 1 and Data Center 2.


**What new switches are required? How should they be connected? What should their names be?**

- The new ``Rack_5`` requires the following equipment:

| Equipment      | Model                   | Quantity |
| -------------- | ----------------------- | -------- |
| Switch         | Cisco 2960-24TT         | 2        |
| Server         | Server-PT               | 6        |
| Additional NIC | PT-HOST-NM-1CFE         | 6        |
| Ethernet cable | Copper Straight-Through | 16       |



**Switch naming table**:

| Display Name        | CLI Hostname    |
| ------------------- | --------------- |
| DC1 Rack 5 Switch A | `DC1R5_SwitchA` |
| DC1 Rack 5 Switch B | `DC1R5_SwitchB` |



**Rack_5 planned topology:**

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/807061a4-2dd2-4403-844a-1b392c1557e9" />



**b. How are the R5 switches connected to the R0 switches?**

| Rack_5 Switch | Interface | Master Switch   | Interface |
| ------------- | --------- | --------------- | --------- |
| Switch A      | Fa0/1     | Master Switch A | Fa0/23    |
| Switch A      | Fa0/2     | Master Switch A | Fa0/24    |
| Switch B      | Fa0/1     | Master Switch B | Fa0/23    |
| Switch B      | Fa0/2     | Master Switch B | Fa0/24    |


**EtherChannel Configuration Table**

| Device            | Interfaces | Channel | Protocol | Mode    |
| ----------------- | ---------- | ------- | -------- | ------- |
| DC1_MasterSwitchA | Fa0/23–24  | Po6     | LACP     | Active  |
| DC1R5_SwitchA     | Fa0/1–2    | Po1     | LACP     | Passive |
| DC1_MasterSwitchB | Fa0/23–24  | Po6     | LACP     | Active  |
| DC1R5_SwitchB     | Fa0/1–2    | Po1     | LACP     | Passive |

All uplinks use static trunk mode with native VLAN 99, as specified in the lab instructions.

**Important:** Port-channel numbers do not have to match between switches. Po6 on a master switch can successfully negotiate with Po1 on a rack switch.



**How many servers should be added to Rack_5? How should they be configured and with what addresses?**

Six servers must be installed. Each server requires two FastEthernet interfaces.

| Server              | FastEthernet0 | FastEthernet1 |
| ------------------- | ------------- | ------------- |
| DC1-R5S1            | 172.16.51.1   | 10.16.51.1    |
| DC1-R5S2            | 172.16.52.1   | 10.16.52.1    |
| DC1-R5S3            | 172.16.53.1   | 10.16.53.1    |
| DC1-R5S4            | 172.16.54.1   | 10.16.54.1    |
| DC1-R5S5            | 172.16.55.1   | 10.16.55.1    |
| DC1-R5S6            | 172.16.56.1   | 10.16.56.1    |
| **Subnet Mask**     | 255.255.0.0   | 255.255.0.0   |
| **Default Gateway** | 172.16.0.254  | 10.16.0.254   |
| **DNS Server**      | 172.16.1.1    | 10.16.1.1     |

All server interfaces use the `/16` subnet mask.

**How should the servers be connected to the network?**

| Server   | Server Fa0 → Switch A | Server Fa1 → Switch B |
| -------- | --------------------- | --------------------- |
| DC1-R5S1 | Fa0/13                | Fa0/13                |
| DC1-R5S2 | Fa0/15                | Fa0/15                |
| DC1-R5S3 | Fa0/17                | Fa0/17                |
| DC1-R5S4 | Fa0/19                | Fa0/19                |
| DC1-R5S5 | Fa0/21                | Fa0/21                |
| DC1-R5S6 | Fa0/23                | Fa0/23                |

All connections use **Copper Straight-Through** cables.

The IP addressing and odd-numbered access port assignments follow the existing rack convention described in your supplied solution.

**How would the above information change for adding a new rack to DC2?**

The hardware and cabling pattern remain the same, but the device names and IP networks change.

| Setting           | DC1 — Toronto | DC2 — Seattle |
| ----------------- | ------------- | ------------- |
| Server Naming     | DC1-R5S1–6    | DC2-R5S1–6    |
| Network A         | 172.16.0.0/16 | 172.30.0.0/16 |
| Network B         | 10.16.0.0/16  | 10.30.0.0/16  |
| Network A Gateway | 172.16.0.254  | 172.30.0.254  |
| Network B Gateway | 10.16.0.254   | 10.30.0.254   |
| First Server Fa0  | 172.16.51.1   | 172.30.51.1   |
| First Server Fa1  | 10.16.51.1    | 10.30.51.1    |

**Note:** You do not need to install equipment in DC2 for this activity. Only the expansion of DC1 is required in Part 3.

The addressing and port assignments above are preserved from your supplied content, with the common server settings added for easier configuration.



------


### Part 3: Configure the Data Center Devices to Expand the Data Center Capacity


#### Step 1: Install the required equipment in Rack_5 

##### Navigate to Rack_5
In Physical Mode, navigate to:
````
Toronto
└── Data Center 1
    └── Data Center 1 Server Room
        ├── Rack_0
        ├── Rack_1
        ├── Rack_2
        ├── Rack_3
        ├── Rack_4
        └── Rack_5
````


##### Install two Cisco 2960 switches

<img width="1262" height="857" alt="image" src="https://github.com/user-attachments/assets/b6a82dd9-51a0-400d-b5ac-97fe39ca673d" />



<img width="1261" height="857" alt="image" src="https://github.com/user-attachments/assets/39d574ae-2a83-487f-b130-eec78f99a6fb" />



<img width="1251" height="852" alt="image" src="https://github.com/user-attachments/assets/e53e3756-5577-4c9b-a0ff-2781553b2ef4" />



<img width="1255" height="860" alt="image" src="https://github.com/user-attachments/assets/df39a924-7ba6-4e98-9b94-0f723a3ca6d4" />



#### Step 2: Configure IP addressing for the servers in Rack_5.

##### Install six servers

Select **End Devices** → **Server**

Drag six servers below the switches:

<img width="1505" height="861" alt="image" src="https://github.com/user-attachments/assets/bdfb90fc-5c27-4d56-af1f-ac926ce3f435" />


Now we see this:

<img width="1515" height="862" alt="image" src="https://github.com/user-attachments/assets/bf28d2fb-e1c5-4c7e-96e4-f1e716de1c4c" />


##### Install the second FastEthernet interface



In this we will config:

| Server   | Interface | IP Address  | Subnet Mask | Default Gateway | DNS Address |
| -------- | --------- | ----------- | ----------- | --------------- | ----------- |
| DC1-R5S1 | Fa0       | 172.16.51.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S1 | Fa1       | 10.16.51.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S2 | Fa0       | 172.16.52.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S2 | Fa1       | 10.16.52.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S3 | Fa0       | 172.16.53.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S3 | Fa1       | 10.16.53.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S4 | Fa0       | 172.16.54.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S4 | Fa1       | 10.16.54.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S5 | Fa0       | 172.16.55.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S5 | Fa1       | 10.16.55.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S6 | Fa0       | 172.16.56.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S6 | Fa1       | 10.16.56.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |

**Note:** All six servers use the same subnet mask, default gateway and DNS server for their respective interfaces. Only the IP addresses change.

Then click on first server:

<img width="1515" height="866" alt="image" src="https://github.com/user-attachments/assets/f7b9e5c0-d737-4f9f-b951-f87010adb7e7" />



<img width="967" height="1005" alt="image" src="https://github.com/user-attachments/assets/042570fb-c49a-4e7d-b2c1-f177f4211e82" />




<img width="972" height="580" alt="image" src="https://github.com/user-attachments/assets/3102da77-3dd1-4047-ba04-d5976c927298" />


Then name it:
````
DC1-R5S1
````

<img width="972" height="712" alt="image" src="https://github.com/user-attachments/assets/9c43f0e5-ab73-4232-adc1-7d67e41e832b" />


<img width="970" height="677" alt="image" src="https://github.com/user-attachments/assets/921b858f-dd00-4866-8826-a221a7c892f9" />


Then change to `FastEthernet1`:

<img width="983" height="665" alt="image" src="https://github.com/user-attachments/assets/e666af39-55be-42f1-a109-27b5ec559710" />


Then rtepeat it like table in above.

| Server   | Interface | IP Address  | Subnet Mask | Default Gateway | DNS Address |
| -------- | --------- | ----------- | ----------- | --------------- | ----------- |
| DC1-R5S1 | Fa0       | 172.16.51.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S1 | Fa1       | 10.16.51.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S2 | Fa0       | 172.16.52.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S2 | Fa1       | 10.16.52.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S3 | Fa0       | 172.16.53.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S3 | Fa1       | 10.16.53.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S4 | Fa0       | 172.16.54.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S4 | Fa1       | 10.16.54.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S5 | Fa0       | 172.16.55.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S5 | Fa1       | 10.16.55.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S6 | Fa0       | 172.16.56.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S6 | Fa1       | 10.16.56.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |

**Note:** All six servers use the same subnet mask, default gateway and DNS server for their respective interfaces. Only the IP addresses change.


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d162c25d-4de4-41a8-aba7-d9492de7ed49" />



Now in this I completed to configure it, so in this I got ``21`` point.



##### Config in each FastEthernet

| Server   | Interface | IP Address  | Subnet Mask | Default Gateway | DNS Address |
| -------- | --------- | ----------- | ----------- | --------------- | ----------- |
| DC1-R5S1 | Fa0       | 172.16.51.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S1 | Fa1       | 10.16.51.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S2 | Fa0       | 172.16.52.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S2 | Fa1       | 10.16.52.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S3 | Fa0       | 172.16.53.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S3 | Fa1       | 10.16.53.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S4 | Fa0       | 172.16.54.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S4 | Fa1       | 10.16.54.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S5 | Fa0       | 172.16.55.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S5 | Fa1       | 10.16.55.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S6 | Fa0       | 172.16.56.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S6 | Fa1       | 10.16.56.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |


In this click on **DC1-R5S1**:

<img width="977" height="548" alt="image" src="https://github.com/user-attachments/assets/cca11d23-c5f5-4a1c-bd60-b7d4dba79189" />


Now we see this.


Then go to **FastEtthernet1**:

<img width="977" height="605" alt="image" src="https://github.com/user-attachments/assets/6f69062b-9812-4464-855f-ffa03908fcfd" />



Then repeat it all six.


**Important Note:**

Please do following this all:

| Server   | Interface | IP Address  | Subnet Mask | Default Gateway | DNS Address |
| -------- | --------- | ----------- | ----------- | --------------- | ----------- |
| DC1-R5S1 | Fa0       | 172.16.51.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S1 | Fa1       | 10.16.51.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S2 | Fa0       | 172.16.52.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S2 | Fa1       | 10.16.52.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S3 | Fa0       | 172.16.53.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S3 | Fa1       | 10.16.53.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S4 | Fa0       | 172.16.54.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S4 | Fa1       | 10.16.54.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S5 | Fa0       | 172.16.55.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S5 | Fa1       | 10.16.55.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |
| DC1-R5S6 | Fa0       | 172.16.56.1 | 255.255.0.0 | 172.16.0.254    | 172.16.1.1  |
| DC1-R5S6 | Fa1       | 10.16.56.1  | 255.255.0.0 | 10.16.0.254     | 10.16.1.1   |


**subnet mask:** ``255.255.0.0``

----




#### Step 3: Configure the display name and hostname for the switches in Rack_5

##### **Configure Switch A**:

Click the first **switch** → **Config** → **Global Settings**:

<img width="1542" height="857" alt="image" src="https://github.com/user-attachments/assets/04b04a4d-6d18-4ecd-9b38-b122eb7c98af" />


| Setting | Value |
| :--- | :--- |
| **Display Name** | DC1 Rack 5 Switch A |
| **Hostname** | DC1R5_SwitchA |

<img width="972" height="771" alt="image" src="https://github.com/user-attachments/assets/a6193a41-f44b-463d-bdc0-9e0cae639643" />


CLI hostname configuration:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname DC1R5_SwitchA
DC1R5_SwitchA(config)# end
DC1R5_SwitchA# write memory
````


##### **Configure Switch B:**
Click the **second switch** → **Config** → **Global Settings**:

<img width="1527" height="850" alt="image" src="https://github.com/user-attachments/assets/9036b9ee-ca6b-4005-a97d-e2722be0987d" />


| Setting | Value |
| :--- | :--- |
| **Display Name** | DC1 Rack 5 Switch B |
| **Hostname** | DC1R5_SwitchB |

<img width="972" height="772" alt="image" src="https://github.com/user-attachments/assets/6df35977-d737-4363-9851-b21f808e68a3" />


````
Switch> enable
Switch# configure terminal
Switch(config)# hostname DC1R5_SwitchB
DC1R5_SwitchB(config)# end
DC1R5_SwitchB# write memory
````



> **Note**: The CLI hostname and Packet Tracer display name are different settings. Both must match the required names.


-----




#### Step 4: Connect cables for the Rack 5 equipment


Select **Connections** → **Copper Straight-Through**:

##### Connect all six servers

Follow this connection table exactly:

| Source   | Source Port | Destination     | Destination Port |
| -------- | ----------- | --------------- | ---------------- |
| DC1-R5S1 | Fa0         | Rack 5 Switch A | Fa0/13           |
| DC1-R5S1 | Fa1         | Rack 5 Switch B | Fa0/13           |
| DC1-R5S2 | Fa0         | Rack 5 Switch A | Fa0/15           |
| DC1-R5S2 | Fa1         | Rack 5 Switch B | Fa0/15           |
| DC1-R5S3 | Fa0         | Rack 5 Switch A | Fa0/17           |
| DC1-R5S3 | Fa1         | Rack 5 Switch B | Fa0/17           |
| DC1-R5S4 | Fa0         | Rack 5 Switch A | Fa0/19           |
| DC1-R5S4 | Fa1         | Rack 5 Switch B | Fa0/19           |
| DC1-R5S5 | Fa0         | Rack 5 Switch A | Fa0/21           |
| DC1-R5S5 | Fa1         | Rack 5 Switch B | Fa0/21           |
| DC1-R5S6 | Fa0         | Rack 5 Switch A | Fa0/23           |
| DC1-R5S6 | Fa1         | Rack 5 Switch B | Fa0/23           |

Complete both connections for each server before moving to the next server.

**Connect Rack 5 Switch A to Master Switch A**

| Source              | Interface | Destination         | Interface |
| ------------------- | --------- | ------------------- | --------- |
| DC1 Rack 5 Switch A | Fa0/1     | DC1 Master Switch A | Fa0/23    |
| DC1 Rack 5 Switch A | Fa0/2     | DC1 Master Switch A | Fa0/24    |

### **Connect Rack 5 Switch B to Master Switch B**

| Source              | Interface | Destination         | Interface |
| ------------------- | --------- | ------------------- | --------- |
| DC1 Rack 5 Switch B | Fa0/1     | DC1 Master Switch B | Fa0/23    |
| DC1 Rack 5 Switch B | Fa0/2     | DC1 Master Switch B | Fa0/24    |

**Cable Type:** Copper Straight-Through\
**Total Connections:** 4 Ethernet cables.

> **Note:** Use the horizontal scrollbar in Physical Mode to move between `Rack_5` and `Rack_0`.


<img width="1547" height="861" alt="image" src="https://github.com/user-attachments/assets/a00d94a1-18c6-4967-aa02-07a9380016b0" />



In this we connect the same others rack.

<img width="1657" height="879" alt="image" src="https://github.com/user-attachments/assets/f861d884-d78c-4ae8-bda8-ea4597f8be63" />


<img width="1667" height="862" alt="image" src="https://github.com/user-attachments/assets/522b5797-d7cc-4386-b510-fd10d062271d" />


Now we completed.


----




#### Step 5: Configure LACP between DC1 Master Switch A and DC1 Rack 5 Switch A.

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/5cf31dde-08fe-4e24-85c1-e3d1c40a52e2" />



##### Configure DC1_MasterSwitchA.

Open the master switch in **Rack_0**:

<img width="1667" height="862" alt="image" src="https://github.com/user-attachments/assets/732677a4-0918-456c-94ee-0f8078dc3f1c" />


````
DC1_MasterSwitchA> enable
DC1_MasterSwitchA# configure terminal

DC1_MasterSwitchA(config)# interface range fastEthernet 0/23 - 24
DC1_MasterSwitchA(config-if-range)# switchport mode trunk
DC1_MasterSwitchA(config-if-range)# switchport trunk native vlan 99
DC1_MasterSwitchA(config-if-range)# channel-group 6 mode active
DC1_MasterSwitchA(config-if-range)# no shutdown
DC1_MasterSwitchA(config-if-range)# exit

DC1_MasterSwitchA(config)# interface port-channel 6
DC1_MasterSwitchA(config-if)# switchport mode trunk
DC1_MasterSwitchA(config-if)# switchport trunk native vlan 99
DC1_MasterSwitchA(config-if)# no shutdown
DC1_MasterSwitchA(config-if)# exit

DC1_MasterSwitchA(config)# end
DC1_MasterSwitchA# write memory
````




##### Configure DC1R5_SwitchA

Open the new switch in **Rack_5**:

<img width="1661" height="857" alt="image" src="https://github.com/user-attachments/assets/23729ad8-8b1a-472d-826c-d4232202503a" />



````
DC1R5_SwitchA> enable
DC1R5_SwitchA# configure terminal

DC1R5_SwitchA(config)# interface range fastEthernet 0/1 - 2
DC1R5_SwitchA(config-if-range)# switchport mode trunk
DC1R5_SwitchA(config-if-range)# switchport trunk native vlan 99
DC1R5_SwitchA(config-if-range)# channel-group 1 mode passive
DC1R5_SwitchA(config-if-range)# no shutdown
DC1R5_SwitchA(config-if-range)# exit

DC1R5_SwitchA(config)# interface port-channel 1
DC1R5_SwitchA(config-if)# switchport mode trunk
DC1R5_SwitchA(config-if)# switchport trunk native vlan 99
DC1R5_SwitchA(config-if)# no shutdown
DC1R5_SwitchA(config-if)# exit

DC1R5_SwitchA(config)# end
DC1R5_SwitchA# write memory
````


----


##### Verify the configuration.
On **Master Switch A**:
````
DC1_MasterSwitchA# show etherchannel summary
DC1_MasterSwitchA# show interfaces trunk
````

<img width="687" height="832" alt="image" src="https://github.com/user-attachments/assets/bff9de7c-c330-4091-94f5-a6c65d2da8ac" />



Now we see:
````
6    Po6(SU)    LACP    Fa0/23(P) Fa0/24(P)
````


-----



#### Step 6: Repeat the above to aggregate the appropriate ports between DC1R5_SwitchB and DC1_MasterSwitchB.


##### Configure DC1_MasterSwitchB

<img width="1666" height="872" alt="image" src="https://github.com/user-attachments/assets/f1051b77-7248-486c-911b-7859eb17b0f0" />


Then go to **CLI**, and type:

````
DC1_MasterSwitchB> enable
DC1_MasterSwitchB# configure terminal

DC1_MasterSwitchB(config)# interface range fastEthernet 0/23 - 24
DC1_MasterSwitchB(config-if-range)# switchport mode trunk
DC1_MasterSwitchB(config-if-range)# switchport trunk native vlan 99
DC1_MasterSwitchB(config-if-range)# channel-group 6 mode active
DC1_MasterSwitchB(config-if-range)# no shutdown
DC1_MasterSwitchB(config-if-range)# exit

DC1_MasterSwitchB(config)# interface port-channel 6
DC1_MasterSwitchB(config-if)# switchport mode trunk
DC1_MasterSwitchB(config-if)# switchport trunk native vlan 99
DC1_MasterSwitchB(config-if)# no shutdown
DC1_MasterSwitchB(config-if)# exit

DC1_MasterSwitchB(config)# end
DC1_MasterSwitchB# write memory
````




##### Configure DC1R5_SwitchB

<img width="1657" height="860" alt="image" src="https://github.com/user-attachments/assets/c2f877ab-94de-4c1e-8a05-7ab366bb1084" />



Then go to **CLI**, and type:
````
DC1R5_SwitchB> enable
DC1R5_SwitchB# configure terminal

DC1R5_SwitchB(config)# interface range fastEthernet 0/1 - 2
DC1R5_SwitchB(config-if-range)# switchport mode trunk
DC1R5_SwitchB(config-if-range)# switchport trunk native vlan 99
DC1R5_SwitchB(config-if-range)# channel-group 1 mode passive
DC1R5_SwitchB(config-if-range)# no shutdown
DC1R5_SwitchB(config-if-range)# exit

DC1R5_SwitchB(config)# interface port-channel 1
DC1R5_SwitchB(config-if)# switchport mode trunk
DC1R5_SwitchB(config-if)# switchport trunk native vlan 99
DC1R5_SwitchB(config-if)# no shutdown
DC1R5_SwitchB(config-if)# exit

DC1R5_SwitchB(config)# end
DC1R5_SwitchB# write memory
````



----


##### Verify the configuration.
On **Master Switch B**:
````
DC1_MasterSwitchB# show etherchannel summary
DC1_MasterSwitchB# show interfaces trunk
````
<img width="542" height="365" alt="image" src="https://github.com/user-attachments/assets/47070094-ab90-496e-b9ef-8db66fa0d9b1" />



Now we see it UP:
````
6      Po6(SU)           LACP   Fa0/23(P) Fa0/24(P) 
````


Now we completed to configure all.


----



#### Now we completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/002ea355-b9d4-4727-b1d3-711d880945a9" />



Now we got full score.



--------------------------
