<h1 align="center"> NetLab Company – Medium Office Network Design Project </h1>


---

## Company profile


**Official project title**: Design and Implementation of a Medium-Sized Office Network Infrastructure for NetLab Company.

**Proposed location**: Phnom Penh, Cambodia

**Office**: Two floors, approximately 50 employees.

**Business activities**: Network design, LAN/WAN installation, router and switch configuration, Wi-Fi deployment, server setup, structured cabling, and ongoing IT support.




## Preparation


### Design the Office


#### **Floor 1 – Business Departments**

| Department / Room        | Employees |
| ------------------------ | --------- |
| Reception                | 2         |
| Administration & HR      | 8         |
| Finance                  | 6         |
| Sales & Customer Support | 10        |
| Meeting Room             | Shared    |
| **Total Employees**      | **26**    |

#### **Floor 2 – Technical Departments**

| Department / Room       | Employees                                            |
| ----------------------- | ---------------------------------------------------- |
| Network Engineering     | 14                                                   |
| Technical Support       | 10                                                   |
| Server Room             | 2 administrators (included in department headcounts) |
| Training / Meeting Room | Shared                                               |
| **Total Employees**     | **24**                                               |


----


### Network architecture

````mermaid

flowchart TB
    INTERNET["Internet / ISP"]
    R1["R1 - Business Router"]
    CORE["SW-CORE - Server Room"]
    F1["SW-FLOOR1 - First Floor"]
    F2["SW-FLOOR2 - Second Floor"]

    INTERNET --> R1
    R1 -->|"802.1Q Trunk"| CORE
    CORE -->|"Trunk"| F1
    F1 -->|"Trunk"| F2

    CORE --> S1["NETLAB-SRV01<br/>DHCP / DNS"]
    CORE --> S2["NETLAB-SRV02<br/>Intranet / FTP"]
    CORE --> NAS["NAS<br/>Backup Storage"]

    F1 --> HR["Administration / HR"]
    F1 --> FIN["Finance"]
    F1 --> SALES["Sales / Support"]
    F1 --> AP1["Staff Wi-Fi"]
    F1 --> AP2["Guest Wi-Fi"]

    F2 --> ENG["Network Engineering"]
    F2 --> TECH["Technical Support"]
    F2 --> AP3["Staff Wi-Fi"]
    F2 --> AP4["Guest Wi-Fi"]
````


---

### Department and VLAN design

| VLAN ID | VLAN Name     | Department / Purpose       |
| ------- | ------------- | -------------------------- |
| 10      | ADMIN_HR      | Administration and HR      |
| 20      | FINANCE       | Finance                    |
| 30      | SALES         | Sales and Customer Support |
| 40      | NETWORK_ENG   | Network Engineering        |
| 50      | TECH_SUPPORT  | Technical Support          |
| 60      | SERVERS       | Internal Servers           |
| 70      | STAFF_WIFI    | Employee Wireless Network  |
| 80      | GUEST_WIFI    | Visitor Wireless Network   |
| 90      | PRINTERS      | Shared Printers            |
| 99      | MANAGEMENT    | Network Device Management  |
| 999     | NATIVE_UNUSED | Unused Native VLAN         |

---


## IPv4 subnetting and addressing plan

| VLAN ID | Network           | Subnet Mask       | Default Gateway |
| ------- | ----------------- | ----------------- | --------------- |
| 40      | `10.10.10.0/27`   | `255.255.255.224` | `10.10.10.1`    |
| 50      | `10.10.10.32/27`  | `255.255.255.224` | `10.10.10.33`   |
| 30      | `10.10.10.64/27`  | `255.255.255.224` | `10.10.10.65`   |
| 70      | `10.10.10.96/27`  | `255.255.255.224` | `10.10.10.97`   |
| 80      | `10.10.10.128/27` | `255.255.255.224` | `10.10.10.129`  |
| 10      | `10.10.10.160/28` | `255.255.255.240` | `10.10.10.161`  |
| 20      | `10.10.10.176/28` | `255.255.255.240` | `10.10.10.177`  |
| 60      | `10.10.10.192/28` | `255.255.255.240` | `10.10.10.193`  |
| 90      | `10.10.10.208/28` | `255.255.255.240` | `10.10.10.209`  |
| 99      | `10.10.10.224/28` | `255.255.255.240` | `10.10.10.225`  |

### **NetLab Company – Subnetting Plan**

| Department / Purpose     | Employees / Devices | Subnet Capacity |
| ------------------------ | ------------------- | --------------- |
| Network Engineering      | 14                  | 30 usable       |
| Technical Support        | 10                  | 30 usable       |
| Sales & Customer Support | 10                  | 30 usable       |
| Staff Wi-Fi              | Up to 25 devices    | 30 usable       |
| Guest Wi-Fi              | Up to 25 devices    | 30 usable       |
| Administration & HR      | 8                   | 14 usable       |
| Finance                  | 6                   | 14 usable       |
| Servers                  | 2 servers           | 14 usable       |
| Printers                 | 3 printers          | 14 usable       |
| Management               | 3 switches          | 14 usable       |
| **Total**                | **50 employees**    | **10 subnets**  |

---

### Server room and server addressing

| Device         | Hostname         | IP Address     | Purpose                       |
| -------------- | ---------------- | -------------- | ----------------------------- |
| Server 1       | `NETLAB-SRV01`   | `10.10.10.194` | DHCP, DNS                     |
| Server 2       | `NETLAB-SRV02`   | `10.10.10.195` | Intranet, FTP / File Services |
| NAS            | `NETLAB-NAS01`   | `10.10.10.196` | Shared Storage and Backup     |
| Core Switch    | `NETLAB-SW-CORE` | `10.10.10.226` | Switch Management             |
| Floor 1 Switch | `NETLAB-SW-F1`   | `10.10.10.227` | Switch Management             |
| Floor 2 Switch | `NETLAB-SW-F2`   | `10.10.10.228` | Switch Management             |


---

## **NetLab Company – Complete Project Budget**

| Item                                           | Quantity  | Unit Price  | Total         |
| ---------------------------------------------- | --------- | ----------- | ------------- |
| ER605 Business Router                          | 1         | $56.00      | $56.00        |
| SG3428MP PoE Switch                            | 2         | $250.00     | $500.00       |
| ES224G Core Switch                             | 1         | $95.00      | $95.00        |
| EAP650 Wi-Fi 6 Access Point                    | 4         | $99.00      | $396.00       |
| Main Tower Server                              | 1         | $1,800.00\* | $1,800.00     |
| Synology DS225+ NAS                            | 1         | $427.90     | $427.90       |
| 4TB NAS Hard Drives                            | 2         | $110.00\*   | $220.00       |
| 12U Network Rack                               | 1         | $135.00     | $135.00       |
| Patch Panels (48 + 24 Ports)                   | 2         | —           | $290.00       |
| Cat6 Cable (305m Boxes)                        | 4         | $120.00     | $480.00       |
| 1500VA UPS                                     | 1         | $95.00      | $95.00        |
| Patch Cords, Jacks, Faceplates, PDU and Labels | Allowance | —           | $300.00\*     |
| Installation and Cable Testing                 | Allowance | —           | $600.00\*     |
| **Subtotal**                                   |           |             | **$5,394.90** |
| Contingency (10%)                              |           |             | **$539.49**   |
| **Estimated Total**                            |           |             | **$5,934.39** |


--------------





## Part 2: Build the project in Cisco Packet Tracer

## **NetLab Company – Packet Tracer Device Inventory**

### **1. Network Infrastructure**

| Category | Device          | Quantity | Name                                |
| -------- | --------------- | -------- | ----------------------------------- |
| Routers  | Cisco 2911      | 1        | `NETLAB-R1`                         |
| Routers  | Cisco 2911      | 1        | `NETLAB-ISP`                        |
| Switches | Cisco 2960-24TT | 3        | `SW-CORE`, `SW-FLOOR1`, `SW-FLOOR2` |

### **2. Servers and End Devices**

| Category    | Device     | Quantity | Name               |
| ----------- | ---------- | -------- | ------------------ |
| End Devices | Server-PT  | 1        | `NETLAB-SRV01`     |
| End Devices | Server-PT  | 1        | `NETLAB-SRV02`     |
| End Devices | Server-PT  | 1        | `NETLAB-NAS01`     |
| End Devices | Server-PT  | 1        | `ISP-WEB01`        |
| End Devices | PC-PT      | 10       | Two per department |
| End Devices | Printer-PT | 1        | `NETLAB-PRINTER01` |

### **3. Wireless Devices**

| Category         | Device         | Quantity | Name                          |
| ---------------- | -------------- | -------- | ----------------------------- |
| Wireless Devices | AccessPoint-PT | 4        | Two per floor for staff/guest |


---


### Arrange our topology

````mermaid

flowchart TB
    ISPWEB["ISP-WEB01"]
    ISP["NETLAB-ISP"]
    R1["NETLAB-R1"]
    CORE["SW-CORE"]
    F1["SW-FLOOR1"]
    F2["SW-FLOOR2"]

    ISP -->|"203.0.113.0/30"| R1
    ISP --> ISPWEB
    R1 -->|"802.1Q trunk"| CORE
    CORE -->|"Trunk"| F1
    F1 -->|"Trunk"| F2

    CORE --> SRV1["NETLAB-SRV01<br/>DHCP / DNS"]
    CORE --> SRV2["NETLAB-SRV02<br/>HTTP / FTP"]
    CORE --> NAS["NETLAB-NAS01<br/>Backup simulation"]
    CORE --> PRINT["Network Printer"]

    F1 --> HR["PCs - Admin / HR"]
    F1 --> FIN["PCs - Finance"]
    F1 --> SALES["PCs - Sales"]
    F1 --> AP1["Staff AP - F1"]
    F1 --> AP2["Guest AP - F1"]

    F2 --> ENG["PCs - Network Engineering"]
    F2 --> TECH["PCs - Technical Support"]
    F2 --> AP3["Staff AP - F2"]
    F2 --> AP4["Guest AP - F2"]
````




---


### **Connect All Devices with Cables**


**Cable type:** ``Copper Straight-Through`` for all 23 wired connections.

### **ISP and Main Network**

| No. | From Device | Port | To Device | Port |
| --- | ----------- | ---- | --------- | ---- |
| 1   | NETLAB-ISP  | G0/0 | NETLAB-R1 | G0/1 |
| 2   | NETLAB-ISP  | G0/1 | ISP-WEB01 | Fa0  |
| 3   | NETLAB-R1   | G0/0 | SW-CORE   | G0/1 |
| 4   | SW-CORE     | G0/2 | SW-FLOOR1 | G0/1 |
| 5   | SW-FLOOR1   | G0/2 | SW-FLOOR2 | G0/1 |



### **Server Room**

| No. | From Device | Port  | To Device        | Port |
| --- | ----------- | ----- | ---------------- | ---- |
| 6   | SW-CORE     | Fa0/1 | NETLAB-SRV01     | Fa0  |
| 7   | SW-CORE     | Fa0/2 | NETLAB-SRV02     | Fa0  |
| 8   | SW-CORE     | Fa0/3 | NETLAB-NAS01     | Fa0  |
| 9   | SW-CORE     | Fa0/4 | NETLAB-PRINTER01 | Fa0  |


### **Floor 1**

| No. | From Device | Port  | To Device     | Port     |
| --- | ----------- | ----- | ------------- | -------- |
| 10  | SW-FLOOR1   | Fa0/1 | PC-ADMIN-01   | Fa0      |
| 11  | SW-FLOOR1   | Fa0/2 | PC-ADMIN-02   | Fa0      |
| 12  | SW-FLOOR1   | Fa0/3 | PC-FINANCE-01 | Fa0      |
| 13  | SW-FLOOR1   | Fa0/4 | PC-FINANCE-02 | Fa0      |
| 14  | SW-FLOOR1   | Fa0/5 | PC-SALES-01   | Fa0      |
| 15  | SW-FLOOR1   | Fa0/6 | PC-SALES-02   | Fa0      |
| 16  | SW-FLOOR1   | Fa0/7 | AP-STAFF-F1   | Ethernet |
| 17  | SW-FLOOR1   | Fa0/8 | AP-GUEST-F1   | Ethernet |


### **Floor 2**

| No. | From Device | Port  | To Device     | Port     |
| --- | ----------- | ----- | ------------- | -------- |
| 18  | SW-FLOOR2   | Fa0/1 | PC-NETENG-01  | Fa0      |
| 19  | SW-FLOOR2   | Fa0/2 | PC-NETENG-02  | Fa0      |
| 20  | SW-FLOOR2   | Fa0/3 | PC-SUPPORT-01 | Fa0      |
| 21  | SW-FLOOR2   | Fa0/4 | PC-SUPPORT-02 | Fa0      |
| 22  | SW-FLOOR2   | Fa0/5 | AP-STAFF-F2   | Ethernet |
| 23  | SW-FLOOR2   | Fa0/6 | AP-GUEST-F2   | Ethernet |


### **Wireless Connections**

These connections use Wi-Fi, not Ethernet cables.

| Laptop       | Wireless Access Point | Wireless Network |
| ------------ | --------------------- | ---------------- |
| LAPTOP-STAFF | AP-STAFF-F1           | NETLAB-STAFF     |
| LAPTOP-GUEST | AP-GUEST-F1           | NETLAB-GUEST     |

The other two access points provide additional wireless coverage on Floor 2.



---


### Architecture

````mermaid

flowchart TB

    %% ==========================================
    %% NETLAB COMPANY - MEDIUM OFFICE NETWORK
    %% COMPLETE PHYSICAL NETWORK TOPOLOGY
    %% ==========================================

    subgraph ISP_NETWORK["SIMULATED ISP / INTERNET"]
        direction LR

        ISP["NETLAB-ISP<br/>Cisco 2911 Router<br/>G0/0: 203.0.113.1/30<br/>G0/1: 198.51.100.1/24"]

        WEB["ISP-WEB01<br/>Server-PT<br/>Fa0: 198.51.100.10/24<br/>External Website"]
    end

    subgraph COMPANY_EDGE["NETLAB COMPANY - NETWORK EDGE"]
        direction TB

        R1["NETLAB-R1<br/>Cisco 2911 Router<br/>G0/1: WAN<br/>G0/0: LAN Trunk<br/>Inter-VLAN Routing"]
    end

    subgraph SERVER_ROOM["NETLAB COMPANY - SERVER ROOM"]
        direction TB

        CORE["SW-CORE<br/>Cisco 2960-24TT<br/>Core Network Switch"]

        subgraph SERVER_INFRASTRUCTURE["SERVER AND STORAGE INFRASTRUCTURE"]
            direction LR

            SRV1["NETLAB-SRV01<br/>Server-PT<br/>DHCP / DNS<br/>10.10.10.194"]

            SRV2["NETLAB-SRV02<br/>Server-PT<br/>Intranet / FTP<br/>10.10.10.195"]

            NAS["NETLAB-NAS01<br/>Server-PT Simulation<br/>Backup Storage<br/>10.10.10.196"]

            PRINTER["NETLAB-PRINTER01<br/>Printer-PT<br/>10.10.10.210"]
        end
    end

    subgraph FLOOR1["FLOOR 1 - BUSINESS DEPARTMENTS"]
        direction TB

        SW1["SW-FLOOR1<br/>Cisco 2960-24TT<br/>Floor 1 Access Switch"]

        subgraph ADMIN_DEPT["ADMINISTRATION AND HR - VLAN 10"]
            direction LR
            ADM1["PC-ADMIN-01<br/>PC-PT"]
            ADM2["PC-ADMIN-02<br/>PC-PT"]
        end

        subgraph FINANCE_DEPT["FINANCE - VLAN 20"]
            direction LR
            FIN1["PC-FINANCE-01<br/>PC-PT"]
            FIN2["PC-FINANCE-02<br/>PC-PT"]
        end

        subgraph SALES_DEPT["SALES AND CUSTOMER SUPPORT - VLAN 30"]
            direction LR
            SALES1["PC-SALES-01<br/>PC-PT"]
            SALES2["PC-SALES-02<br/>PC-PT"]
        end

        subgraph FLOOR1_WIFI["FLOOR 1 WIRELESS NETWORK"]
            direction LR

            AP1["AP-STAFF-F1<br/>AccessPoint-PT<br/>VLAN 70"]

            AP2["AP-GUEST-F1<br/>AccessPoint-PT<br/>VLAN 80"]
        end
    end

    subgraph FLOOR2["FLOOR 2 - TECHNICAL DEPARTMENTS"]
        direction TB

        SW2["SW-FLOOR2<br/>Cisco 2960-24TT<br/>Floor 2 Access Switch"]

        subgraph NETWORK_ENG["NETWORK ENGINEERING - VLAN 40"]
            direction LR
            ENG1["PC-NETENG-01<br/>PC-PT"]
            ENG2["PC-NETENG-02<br/>PC-PT"]
        end

        subgraph TECH_SUPPORT["TECHNICAL SUPPORT - VLAN 50"]
            direction LR
            TECH1["PC-SUPPORT-01<br/>PC-PT"]
            TECH2["PC-SUPPORT-02<br/>PC-PT"]
        end

        subgraph FLOOR2_WIFI["FLOOR 2 WIRELESS NETWORK"]
            direction LR

            AP3["AP-STAFF-F2<br/>AccessPoint-PT<br/>VLAN 70"]

            AP4["AP-GUEST-F2<br/>AccessPoint-PT<br/>VLAN 80"]
        end

        subgraph WIRELESS_CLIENTS["WIRELESS CLIENT DEVICES"]
            direction LR

            LAP1["LAPTOP-STAFF<br/>Laptop-PT"]

            LAP2["LAPTOP-GUEST<br/>Laptop-PT"]
        end
    end

    %% ==========================================
    %% MAIN ISP AND ROUTER CONNECTIONS
    %% COPPER STRAIGHT-THROUGH
    %% ==========================================

    ISP -->|"01 - Copper Straight-Through<br/>ISP G0/0 ↔ R1 G0/1"| R1

    ISP -->|"02 - Copper Straight-Through<br/>ISP G0/1 ↔ WEB Fa0"| WEB

    %% ==========================================
    %% ROUTER TO CORE SWITCH
    %% ==========================================

    R1 -->|"03 - Copper Straight-Through<br/>R1 G0/0 ↔ CORE G0/1<br/>802.1Q Trunk"| CORE

    %% ==========================================
    %% CORE TO FLOOR SWITCHES
    %% ==========================================

    CORE -->|"04 - Copper Straight-Through<br/>CORE G0/2 ↔ FLOOR1 G0/1<br/>Trunk"| SW1

    SW1 -->|"05 - Copper Straight-Through<br/>FLOOR1 G0/2 ↔ FLOOR2 G0/1<br/>Trunk"| SW2

    %% ==========================================
    %% CORE SWITCH TO SERVERS AND PRINTER
    %% ==========================================

    CORE -->|"06 - Copper Straight-Through<br/>CORE Fa0/1 ↔ SRV01 Fa0<br/>VLAN 60"| SRV1

    CORE -->|"07 - Copper Straight-Through<br/>CORE Fa0/2 ↔ SRV02 Fa0<br/>VLAN 60"| SRV2

    CORE -->|"08 - Copper Straight-Through<br/>CORE Fa0/3 ↔ NAS Fa0<br/>VLAN 60"| NAS

    CORE -->|"09 - Copper Straight-Through<br/>CORE Fa0/4 ↔ PRINTER Fa0<br/>VLAN 90"| PRINTER

    %% ==========================================
    %% FLOOR 1 - ADMINISTRATION AND HR
    %% ==========================================

    SW1 -->|"10 - Copper Straight-Through<br/>FLOOR1 Fa0/1 ↔ ADMIN01 Fa0"| ADM1

    SW1 -->|"11 - Copper Straight-Through<br/>FLOOR1 Fa0/2 ↔ ADMIN02 Fa0"| ADM2

    %% ==========================================
    %% FLOOR 1 - FINANCE
    %% ==========================================

    SW1 -->|"12 - Copper Straight-Through<br/>FLOOR1 Fa0/3 ↔ FINANCE01 Fa0"| FIN1

    SW1 -->|"13 - Copper Straight-Through<br/>FLOOR1 Fa0/4 ↔ FINANCE02 Fa0"| FIN2

    %% ==========================================
    %% FLOOR 1 - SALES
    %% ==========================================

    SW1 -->|"14 - Copper Straight-Through<br/>FLOOR1 Fa0/5 ↔ SALES01 Fa0"| SALES1

    SW1 -->|"15 - Copper Straight-Through<br/>FLOOR1 Fa0/6 ↔ SALES02 Fa0"| SALES2

    %% ==========================================
    %% FLOOR 1 - WIRELESS ACCESS POINTS
    %% ==========================================

    SW1 -->|"16 - Copper Straight-Through<br/>FLOOR1 Fa0/7 ↔ STAFF AP Ethernet"| AP1

    SW1 -->|"17 - Copper Straight-Through<br/>FLOOR1 Fa0/8 ↔ GUEST AP Ethernet"| AP2

    %% ==========================================
    %% FLOOR 2 - NETWORK ENGINEERING
    %% ==========================================

    SW2 -->|"18 - Copper Straight-Through<br/>FLOOR2 Fa0/1 ↔ NETENG01 Fa0"| ENG1

    SW2 -->|"19 - Copper Straight-Through<br/>FLOOR2 Fa0/2 ↔ NETENG02 Fa0"| ENG2

    %% ==========================================
    %% FLOOR 2 - TECHNICAL SUPPORT
    %% ==========================================

    SW2 -->|"20 - Copper Straight-Through<br/>FLOOR2 Fa0/3 ↔ SUPPORT01 Fa0"| TECH1

    SW2 -->|"21 - Copper Straight-Through<br/>FLOOR2 Fa0/4 ↔ SUPPORT02 Fa0"| TECH2

    %% ==========================================
    %% FLOOR 2 - WIRELESS ACCESS POINTS
    %% ==========================================

    SW2 -->|"22 - Copper Straight-Through<br/>FLOOR2 Fa0/5 ↔ STAFF AP Ethernet"| AP3

    SW2 -->|"23 - Copper Straight-Through<br/>FLOOR2 Fa0/6 ↔ GUEST AP Ethernet"| AP4

    %% ==========================================
    %% WIRELESS CONNECTIONS - NO CABLE
    %% ==========================================

    AP1 -.->|"Wi-Fi: NETLAB-STAFF"| LAP1

    AP2 -.->|"Wi-Fi: NETLAB-GUEST"| LAP2

    %% ==========================================
    %% VISUAL STYLES
    %% ==========================================

    classDef router fill:#DCEBFF,stroke:#2563EB,color:#102A43,stroke-width:2px
    classDef switches fill:#D9F2E6,stroke:#16834A,color:#10452A,stroke-width:2px
    classDef servers fill:#FFF0D6,stroke:#C47A12,color:#603C0A,stroke-width:2px
    classDef computers fill:#F0E5FF,stroke:#8053B7,color:#38205A
    classDef wireless fill:#DFF6F5,stroke:#138A86,color:#064B48
    classDef isp fill:#FFE4E6,stroke:#BE123C,color:#6F1230
    classDef printer fill:#EEEEEE,stroke:#555555,color:#222222

    class R1,ISP router
    class CORE,SW1,SW2 switches
    class SRV1,SRV2,NAS servers
    class WEB isp
    class ADM1,ADM2,FIN1,FIN2,SALES1,SALES2,ENG1,ENG2,TECH1,TECH2,LAP1,LAP2 computers
    class AP1,AP2,AP3,AP4 wireless
    class PRINTER printer
````






































































