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

    %% =========================================
    %% NETLAB COMPANY
    %% ENTERPRISE NETWORK INFRASTRUCTURE
    %% =========================================

    %% -------- ISP / WAN --------
    subgraph WAN["WAN / ISP INFRASTRUCTURE"]
        direction LR
        ISP["NETLAB-ISP<br/>Cisco 2911<br/>G0/0: 203.0.113.1/30<br/>G0/1: 198.51.100.1/24"]
        WEB["ISP-WEB01<br/>External Web Server<br/>198.51.100.10/24"]
        ISP -->|"01 | Copper Straight-Through<br/>G0/1 ↔ Fa0"| WEB
    end

    %% -------- OFFICE EDGE --------
    subgraph EDGE["NETLAB COMPANY - NETWORK EDGE"]
        direction TB
        R1["NETLAB-R1<br/>Cisco 2911 Router<br/>Office WAN / LAN Gateway<br/>Inter-VLAN Routing"]
    end

    ISP <-->|"02 | Copper Straight-Through<br/>ISP G0/0 ↔ R1 G0/1<br/>203.0.113.0/30"| R1

    %% -------- CENTRAL CORE --------
    subgraph DATACENTER["NETLAB COMPANY - MAIN SERVER ROOM / CORE"]
        direction TB

        CORE["SW-CORE<br/>Cisco Catalyst 2960-24TT<br/>Central Core Switch"]

        subgraph SERVERS["SERVER AND STORAGE ZONE - VLAN 60"]
            direction LR
            DHCP["NETLAB-SRV01<br/>DHCP / DNS<br/>10.10.10.194"]

            INTRANET["NETLAB-SRV02<br/>Intranet / FTP<br/>10.10.10.195"]

            NAS["NETLAB-NAS01<br/>Backup Storage Simulation<br/>10.10.10.196"]
        end

        subgraph PRINTING["NETWORK PRINTING - VLAN 90"]
            direction LR
            PRINTER["NETLAB-PRINTER01<br/>Network Printer<br/>10.10.10.210"]
        end
    end

    R1 <-->|"03 | Copper Straight-Through<br/>R1 G0/0 ↔ CORE Fa0/24<br/>802.1Q Router Trunk"| CORE

    CORE <-->|"04 | Gigabit Uplink<br/>CORE Gi0/1 ↔ FLOOR1 Gi0/1<br/>802.1Q Trunk"| SW1

    CORE <-->|"05 | Gigabit Uplink<br/>CORE Gi0/2 ↔ FLOOR2 Gi0/1<br/>802.1Q Trunk"| SW2

    CORE -->|"06 | Copper Straight-Through<br/>Fa0/1 ↔ Fa0"| DHCP
    CORE -->|"07 | Copper Straight-Through<br/>Fa0/2 ↔ Fa0"| INTRANET
    CORE -->|"08 | Copper Straight-Through<br/>Fa0/3 ↔ Fa0"| NAS
    CORE -->|"09 | Copper Straight-Through<br/>Fa0/4 ↔ Fa0"| PRINTER

    %% -------- FLOOR 1 --------
    subgraph FLOOR1["FLOOR 1 - BUSINESS OPERATIONS"]
        direction TB

        SW1["SW-FLOOR1<br/>Cisco Catalyst 2960-24TT<br/>Floor 1 Access Switch"]

        subgraph ADMIN["ADMINISTRATION / HR - VLAN 10"]
            direction LR
            A1["PC-ADMIN-01<br/>PC-PT"]
            A2["PC-ADMIN-02<br/>PC-PT"]
        end

        subgraph FINANCE["FINANCE - VLAN 20"]
            direction LR
            F1["PC-FINANCE-01<br/>PC-PT"]
            F2["PC-FINANCE-02<br/>PC-PT"]
        end

        subgraph SALES["SALES / CUSTOMER SUPPORT - VLAN 30"]
            direction LR
            S1["PC-SALES-01<br/>PC-PT"]
            S2["PC-SALES-02<br/>PC-PT"]
        end

        subgraph WIFI1["FLOOR 1 WIRELESS"]
            direction LR
            AP1["AP-STAFF-F1<br/>Staff Wi-Fi<br/>VLAN 70"]
            AP2["AP-GUEST-F1<br/>Guest Wi-Fi<br/>VLAN 80"]
        end
    end

    %% FLOOR 1 WIRED LINKS
    SW1 -->|"10 | Copper Straight-Through<br/>Fa0/1 ↔ Fa0"| A1
    SW1 -->|"11 | Copper Straight-Through<br/>Fa0/2 ↔ Fa0"| A2

    SW1 -->|"12 | Copper Straight-Through<br/>Fa0/3 ↔ Fa0"| F1
    SW1 -->|"13 | Copper Straight-Through<br/>Fa0/4 ↔ Fa0"| F2

    SW1 -->|"14 | Copper Straight-Through<br/>Fa0/5 ↔ Fa0"| S1
    SW1 -->|"15 | Copper Straight-Through<br/>Fa0/6 ↔ Fa0"| S2

    SW1 -->|"16 | Copper Straight-Through<br/>Fa0/7 ↔ Port 0"| AP1
    SW1 -->|"17 | Copper Straight-Through<br/>Fa0/8 ↔ Port 0"| AP2

    %% -------- FLOOR 2 --------
    subgraph FLOOR2["FLOOR 2 - TECHNICAL OPERATIONS"]
        direction TB

        SW2["SW-FLOOR2<br/>Cisco Catalyst 2960-24TT<br/>Floor 2 Access Switch"]

        subgraph ENGINEERING["NETWORK ENGINEERING - VLAN 40"]
            direction LR
            N1["PC-NETENG-01<br/>PC-PT"]
            N2["PC-NETENG-02<br/>PC-PT"]
        end

        subgraph SUPPORT["TECHNICAL SUPPORT - VLAN 50"]
            direction LR
            T1["PC-SUPPORT-01<br/>PC-PT"]
            T2["PC-SUPPORT-02<br/>PC-PT"]
        end

        subgraph WIFI2["FLOOR 2 WIRELESS"]
            direction LR
            AP3["AP-STAFF-F2<br/>Staff Wi-Fi<br/>VLAN 70"]
            AP4["AP-GUEST-F2<br/>Guest Wi-Fi<br/>VLAN 80"]
        end
    end

    %% FLOOR 2 WIRED LINKS
    SW2 -->|"18 | Copper Straight-Through<br/>Fa0/1 ↔ Fa0"| N1
    SW2 -->|"19 | Copper Straight-Through<br/>Fa0/2 ↔ Fa0"| N2

    SW2 -->|"20 | Copper Straight-Through<br/>Fa0/3 ↔ Fa0"| T1
    SW2 -->|"21 | Copper Straight-Through<br/>Fa0/4 ↔ Fa0"| T2

    SW2 -->|"22 | Copper Straight-Through<br/>Fa0/5 ↔ Port 0"| AP3
    SW2 -->|"23 | Copper Straight-Through<br/>Fa0/6 ↔ Port 0"| AP4

    %% -------- WIRELESS CLIENTS --------
    subgraph CLIENTS["WIRELESS ENDPOINTS"]
        direction LR
        LAP1["LAPTOP-STAFF<br/>Staff Employee"]
        LAP2["LAPTOP-GUEST<br/>Guest Visitor"]
    end

    AP1 -.->|"Wi-Fi Association<br/>NETLAB-STAFF"| LAP1
    AP2 -.->|"Wi-Fi Association<br/>NETLAB-GUEST"| LAP2

    %% -------- STYLING --------
    classDef routers fill:#DCEBFF,stroke:#2563EB,color:#12304A,stroke-width:2px
    classDef switches fill:#D9F2E6,stroke:#15803D,color:#14532D,stroke-width:2px
    classDef servers fill:#FFF1D6,stroke:#D97706,color:#713F12,stroke-width:2px
    classDef PCs fill:#EDE9FE,stroke:#7C3AED,color:#3B0764
    classDef APs fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef printers fill:#E5E7EB,stroke:#4B5563,color:#1F2937
    classDef external fill:#FFE4E6,stroke:#E11D48,color:#881337

    class R1,ISP routers
    class CORE,SW1,SW2 switches
    class DHCP,INTRANET,NAS servers
    class WEB external
    class A1,A2,F1,F2,S1,S2,N1,N2,T1,T2,LAP1,LAP2 PCs
    class AP1,AP2,AP3,AP4 APs
    class PRINTER printers
````






































































