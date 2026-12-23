<h1> Structure </h1>


---


## Company Profile

**NETLAB COMPANY**


**Official project title:** Design and Implementation of a Medium-Sized Office Network Infrastructure for NetLab Company Using Cisco Packet Tracer.

> **NetLab Company** is a medium-sized IT solutions and network support company located in Phnom Penh, Cambodia.

> The company provides network infrastructure installation, LAN and WAN configuration, router and switch deployment, wireless networking, server installation, structured cabling, and ongoing IT support.


---



### Project objectives
Our project should achieve these objectives:
1. Design a medium-sized office network for 50 employees.
2. Connect two office floors.
3. Create separate network segments for departments.
4. Configure VLANs and trunk connections.
5. Implement inter-VLAN routing using a multilayer switch.
6. Configure the company router and simulated ISP.
7. Configure DHCP and DNS servers.
8. Host an internal company website.
9. Configure employee and guest wireless networks.
10. Connect shared network printers and storage.
11. Test communication between network devices.
12. Present a complete network design and equipment budget.


----





## PART 2: Office design

### Employee distribution

We will preserve our original office structure.

#### **Floor 1 - Business Departments**

| Department / Room        | Employees |
| ------------------------ | --------- |
| Reception                | 2         |
| Administration & HR      | 8         |
| Finance                  | 6         |
| Sales & Customer Support | 10        |
| Meeting Room             | Shared    |
| **Total**                | **26**    |

#### **Floor 2 - Technical Departments**

| Department / Room       | Employees                                         |
| ----------------------- | ------------------------------------------------- |
| Network Engineering     | 14                                                |
| Technical Support       | 10                                                |
| Server Room             | 2 administrators included in department headcount |
| Training / Meeting Room | Shared                                            |
| **Total**               | **24**                                            |

---


### Network architecture diagram


<img width="4432" height="2778" alt="image" src="https://github.com/user-attachments/assets/6f182144-f7cc-49ef-919b-b0b86e48a1ef" />



---



## PART 3 - Packet Tracer device selection


### Device inventory

Use these exact device models in Cisco Packet Tracer.

| Category                    | Packet Tracer Device | Quantity | Device Name      |
| --------------------------- | -------------------- | -------- | ---------------- |
| Router                      | Cisco 2911           | 1        | NETLAB-R1        |
| Router                      | Cisco 2911           | 1        | NETLAB-ISP       |
| Multilayer Switch           | Cisco 3560-24PS      | 1        | SW-CORE          |
| Access Switch               | Cisco 2960-24TT      | 1        | SW-FLOOR1        |
| Access Switch               | Cisco 2960-24TT      | 1        | SW-FLOOR2        |
| Server                      | Server-PT            | 1        | NETLAB-SRV01     |
| Server                      | Server-PT            | 1        | NETLAB-SRV02     |
| Server / Storage Simulation | Server-PT            | 1        | NETLAB-NAS01     |
| External Web Server         | Server-PT            | 1        | ISP-WEB01        |
| Desktop                     | PC-PT                | 10       | Employee PCs     |
| Printer                     | Printer-PT           | 1        | NETLAB-PRINTER01 |
| Wireless Access Point       | AccessPoint-PT       | 4        | Four APs         |
| **Total**                   |                      | **24**   |                  |


----


## PART 4: Complete physical cabling diagram

### Master physical topology with all connections

This diagram includes all the physical devices and their cable connections

<img width="6898" height="2126" alt="image" src="https://github.com/user-attachments/assets/0570eb37-c1ef-4d42-bb17-72fe673d64ac" />





---


### Full Physical Connection Table 

**Cable type:** Copper Straight-Through for all 23 Ethernet connections.





Understood. We will use **separate tables for every network section**, exactly like your example. I will also add a **Cable Type** column so you know which cable to select in Cisco Packet Tracer.

# **4. Router and core connections**

| No. | From Device | Interface | To Device  | Interface | Cable Type              |
| --- | ----------- | --------- | ---------- | --------- | ----------------------- |
| 1   | NETLAB-R1   | G0/0      | SW-CORE    | Fa0/24    | Copper Straight-Through |
| 2   | NETLAB-R1   | G0/1      | NETLAB-ISP | G0/0      | Copper Cross-Over       |
| 3   | NETLAB-ISP  | G0/1      | ISP-WEB01  | Fa0       | Copper Straight-Through |
| 4   | SW-CORE     | G0/1      | SW-FLOOR1  | G0/1      | Copper Cross-Over       |
| 5   | SW-CORE     | G0/2      | SW-FLOOR2  | G0/1      | Copper Cross-Over       |

# **5. Central server room**

| No. | From Device | Interface | To Device        | Interface | Cable Type       | VLAN |
| --- | ----------- | --------- | ---------------- | --------- | ---------------- | ---- |
| 6   | SW-CORE     | Fa0/1     | NETLAB-SRV01     | Fa0       | Straight-Through | 60   |
| 7   | SW-CORE     | Fa0/2     | NETLAB-SRV02     | Fa0       | Straight-Through | 60   |
| 8   | SW-CORE     | Fa0/3     | NETLAB-NAS01     | Fa0       | Straight-Through | 60   |
| 9   | SW-CORE     | Fa0/4     | NETLAB-PRINTER01 | Fa0       | Straight-Through | 90   |

# **6. Floor 1 — SW-FLOOR1**

11 access connections

| No. | From Device  | Interface | SW-FLOOR1 Port | Cable Type       | VLAN |
| --- | ------------ | --------- | -------------- | ---------------- | ---- |
| 10  | HR-PC01      | Fa0       | Fa0/1          | Straight-Through | 10   |
| 11  | HR-PC02      | Fa0       | Fa0/2          | Straight-Through | 10   |
| 12  | HR-PC03      | Fa0       | Fa0/3          | Straight-Through | 10   |
| 13  | ADMIN-PC01   | Fa0       | Fa0/4          | Straight-Through | 10   |
| 14  | ADMIN-PC02   | Fa0       | Fa0/5          | Straight-Through | 10   |
| 15  | FINANCE-PC01 | Fa0       | Fa0/6          | Straight-Through | 20   |
| 16  | FINANCE-PC02 | Fa0       | Fa0/7          | Straight-Through | 20   |
| 17  | SALES-PC01   | Fa0       | Fa0/8          | Straight-Through | 30   |
| 18  | SALES-PC02   | Fa0       | Fa0/9          | Straight-Through | 30   |
| 19  | AP-STAFF-F1  | Port 0    | Fa0/10         | Straight-Through | 70   |
| 20  | AP-GUEST-F1  | Port 0    | Fa0/11         | Straight-Through | 80   |

**Floor 1 uplink**

| From Device | Interface | To Device | Interface | Cable Type        |
| ----------- | --------- | --------- | --------- | ----------------- |
| SW-FLOOR1   | G0/1      | SW-CORE   | G0/1      | Copper Cross-Over |

# **7. Floor 2 — SW-FLOOR2**

7 access connections

| No. | From Device | Interface | SW-FLOOR2 Port | Cable Type       | VLAN |
| --- | ----------- | --------- | -------------- | ---------------- | ---- |
| 21  | ENG-PC01    | Fa0       | Fa0/1          | Straight-Through | 40   |
| 22  | ENG-PC02    | Fa0       | Fa0/2          | Straight-Through | 40   |
| 23  | ENG-PC03    | Fa0       | Fa0/3          | Straight-Through | 40   |
| 24  | TECH-PC01   | Fa0       | Fa0/4          | Straight-Through | 50   |
| 25  | TECH-PC02   | Fa0       | Fa0/5          | Straight-Through | 50   |
| 26  | AP-STAFF-F2 | Port 0    | Fa0/6          | Straight-Through | 70   |
| 27  | AP-GUEST-F2 | Port 0    | Fa0/7          | Straight-Through | 80   |

**Floor 2 uplink**

| From Device | Interface | To Device | Interface | Cable Type        |
| ----------- | --------- | --------- | --------- | ----------------- |
| SW-FLOOR2   | G0/1      | SW-CORE   | G0/2      | Copper Cross-Over |





# **9. Important: VLAN 99 vs VLAN 999**

| VLAN | Name          | Purpose                                                                  |
| ---- | ------------- | ------------------------------------------------------------------------ |
| 99   | MANAGEMENT    | Management IP addresses for switches                                     |
| 999  | NATIVE_UNUSED | Native VLAN on trunk connections; unused ports can also be assigned here |

**Do not confuse VLAN 999 with physical interface Fa0/999.** It is a VLAN ID, not a switch port.

For your project, VLAN 999 will be configured on these trunk connections:

| From         | To             | Native VLAN |
| ------------ | -------------- | ----------- |
| SW-CORE G0/1 | SW-FLOOR1 G0/1 | 999         |
| SW-CORE G0/2 | SW-FLOOR2 G0/1 | 999         |

The router connection to SW-CORE Fa0/24 is a routed connection, not a trunk.







---



## Part 5: VLAN and IPv4 addressing design

### **VLAN Design and Allocation**:

The NetLab Company network will use **10 active VLANs** and **1 unused native VLAN** for network segmentation and management.

| VLAN ID | VLAN Name     | Department / Purpose     |
| ------- | ------------- | ------------------------ |
| 10      | ADMIN_HR      | Administration and HR    |
| 20      | FINANCE       | Finance                  |
| 30      | SALES         | Sales & Customer Support |
| 40      | NETWORK_ENG   | Network Engineering      |
| 50      | TECH_SUPPORT  | Technical Support        |
| 60      | SERVERS       | Internal servers         |
| 70      | STAFF_WIFI    | Employee wireless        |
| 80      | GUEST_WIFI    | Guest wireless           |
| 90      | PRINTERS      | Shared printers          |
| 99      | MANAGEMENT    | Switch management        |
| 999     | NATIVE_UNUSED | Unused native VLAN       |


---




### Full subnetting plan

We will retain the VLSM addressing plan from our uploaded project.

> The network uses the private IP address range `10.10.10.0/24`, divided into 10 subnets for the 10 active VLANs.

| VLAN | Network / CIDR    | Subnet Mask       | Default Gateway | Usable Host Capacity |
| ---- | ----------------- | ----------------- | --------------- | -------------------- |
| 40   | `10.10.10.0/27`   | `255.255.255.224` | `10.10.10.1`    | 30                   |
| 50   | `10.10.10.32/27`  | `255.255.255.224` | `10.10.10.33`   | 30                   |
| 30   | `10.10.10.64/27`  | `255.255.255.224` | `10.10.10.65`   | 30                   |
| 70   | `10.10.10.96/27`  | `255.255.255.224` | `10.10.10.97`   | 30                   |
| 80   | `10.10.10.128/27` | `255.255.255.224` | `10.10.10.129`  | 30                   |
| 10   | `10.10.10.160/28` | `255.255.255.240` | `10.10.10.161`  | 14                   |
| 20   | `10.10.10.176/28` | `255.255.255.240` | `10.10.10.177`  | 14                   |
| 60   | `10.10.10.192/28` | `255.255.255.240` | `10.10.10.193`  | 14                   |
| 90   | `10.10.10.208/28` | `255.255.255.240` | `10.10.10.209`  | 14                   |
| 99   | `10.10.10.224/28` | `255.255.255.240` | `10.10.10.225`  | 14                   |


---

### Network Addressing Diagram 


<img width="4010" height="730" alt="image" src="https://github.com/user-attachments/assets/3b993eb6-2df5-4133-88d8-4b60b8ab5420" />



> The ``/27`` networks are for larger departments or wireless networks. The ``/28`` networks are used for smaller departments and infrastructure devices.


---


## PART 6: Router and server IP addresses


### WAN and routed-link addressing

We need a separate IP range for the connection between the multilayer switch and the company router, and another for the ISP connection.

| Device     | Interface | IP Address      | Subnet Mask       |
| ---------- | --------- | --------------- | ----------------- |
| NETLAB-R1  | G0/0      | `10.255.255.1`  | `255.255.255.252` |
| SW-CORE    | Fa0/24    | `10.255.255.2`  | `255.255.255.252` |
| NETLAB-R1  | G0/1      | `203.0.113.2`   | `255.255.255.252` |
| NETLAB-ISP | G0/0      | `203.0.113.1`   | `255.255.255.252` |
| NETLAB-ISP | G0/1      | `198.51.100.1`  | `255.255.255.0`   |
| ISP-WEB01  | Fa0       | `198.51.100.10` | `255.255.255.0`   |

> These addresses are for laboratory use. The ``203.0.113.0/24`` and ``198.51.100.0/24`` networks are reserved documentation ranges, so they do not provide access to the real public Internet.


### Server room addressing

| Device   | Hostname         | IP Address     | VLAN | Default Gateway |
| -------- | ---------------- | -------------- | ---- | --------------- |
| Server 1 | NETLAB-SRV01     | `10.10.10.194` | 60   | `10.10.10.193`  |
| Server 2 | NETLAB-SRV02     | `10.10.10.195` | 60   | `10.10.10.193`  |
| NAS      | NETLAB-NAS01     | `10.10.10.196` | 60   | `10.10.10.193`  |
| Printer  | NETLAB-PRINTER01 | `10.10.10.210` | 90   | `10.10.10.209`  |


### Network switch management addresses

| Switch    | Management Interface | IP Address     | Default Gateway |
| --------- | -------------------- | -------------- | --------------- |
| SW-CORE   | VLAN 99 (SVI)        | `10.10.10.225` | Connected SVI   |
| SW-FLOOR1 | VLAN 99 (SVI)        | `10.10.10.227` | `10.10.10.225`  |
| SW-FLOOR2 | VLAN 99 (SVI)        | `10.10.10.228` | `10.10.10.225`  |


---



## PART 8: Build the topology in Packet Tracer

### Create your Packet Tracer project
































































