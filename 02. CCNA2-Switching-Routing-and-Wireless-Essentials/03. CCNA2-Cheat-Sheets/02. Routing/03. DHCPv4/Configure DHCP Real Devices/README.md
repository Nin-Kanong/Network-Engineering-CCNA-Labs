<h1 align="center"> Configure DHCP Server on Cisco Router - Physical Lab </h1>



---

## Table of Contents

- [1. Preparation Devices](#1-preparation-devices)
  - [Cisco Devices](#cisco-devices)
  - [Network Topology](#network-topology)
  - [IP Addressing Table](#ip-addressing-table)
  - [DHCP Pool Configuration Table](#dhcp-pool-configuration-table)
  - [Connect the Physical Devices](#connect-the-physical-devices)
    - [Cable Type: Copper Straight-Through](#cable-type-copper-straight-through)

- [2. Connect to Cisco Devices Using PuTTY](#2-connect-to-cisco-devices-using-putty)
  - [Step 1: Connect the Console Cable](#step-1-connect-the-console-cable)
  - [Step 2: Check the COM Port](#step-2-check-the-com-port)
  - [Step 3: Configure PuTTY](#step-3-configure-putty)
  - [Verify Devices Before Configuration](#verify-devices-before-configuration)
  - [On Router R1](#on-router-r1)

- [3. Configure DHCP Server on Router R1](#3-configure-dhcp-server-on-router-r1)
  - [Step 1: Basic Configuration](#step-1-basic-configuration)
  - [Step 2: Configure FastEthernet0/0 for LAN 1](#step-2-configure-fastethernet00-for-lan-1)
  - [Step 3: Configure FastEthernet0/1 for LAN 2](#step-3-configure-fastethernet01-for-lan-2)
  - [Step 4: Configure DHCP Excluded Addresses](#step-4-configure-dhcp-excluded-addresses)
  - [Step 5: Create DHCP Pool LAN1](#step-5-create-dhcp-pool-lan1)
  - [Step 6: Create DHCP Pool LAN2](#step-6-create-dhcp-pool-lan2)
  - [Step 7: Save Configuration](#step-7-save-configuration)

- [4. Configure Switch SW1](#4-configure-switch-sw1)
  - [Step 1: Basic Configuration](#step-1-basic-configuration-1)
  - [Step 2: Create VLAN 10](#step-2-create-vlan-10)
  - [Step 3: Configure Interface Connecting to Router](#step-3-configure-interface-connecting-to-router)
  - [Step 4: Configure Interface Connecting to PC1](#step-4-configure-interface-connecting-to-pc1)
  - [Step 5: Configure Management IP Address](#step-5-configure-management-ip-address)
  - [Step 6: Configure Default Gateway](#step-6-configure-default-gateway)
  - [Step 7: Save Configuration](#step-7-save-configuration-1)

- [5. Configure Switch SW2](#5-configure-switch-sw2)
  - [Step 1: Basic Configuration](#step-1-basic-configuration-2)
  - [Step 2: Create VLAN 20](#step-2-create-vlan-20)
  - [Step 3: Configure Interface Connecting to Router](#step-3-configure-interface-connecting-to-router-1)
  - [Step 4: Configure Interface Connecting to PC2](#step-4-configure-interface-connecting-to-pc2)
  - [Step 5: Configure Management IP Address](#step-5-configure-management-ip-address-1)
  - [Step 6: Configure Default Gateway](#step-6-configure-default-gateway-1)
  - [Step 7: Save Configuration](#step-7-save-configuration-2)
  - [Configuration Summary](#configuration-summary)

- [6. Verify DHCP Server on Router R1](#6-verify-dhcp-server-on-router-r1)
  - [Verify on Router](#verify-on-router)
    - [Step 1: Verify Router Interfaces](#step-1-verify-router-interfaces)
    - [Step 2: Verify DHCP Pool](#step-2-verify-dhcp-pool)
    - [Step 3: Verify Assigned IP Addresses](#step-3-verify-assigned-ip-addresses)
  - [Verify on Each Switch](#verify-on-each-switch)
    - [On SW1](#on-sw1)
    - [On SW2](#on-sw2)

- [7. Configure Windows PC1 and PC2](#7-configure-windows-pc1-and-pc2)
  - [Step 2: Open Ethernet Properties](#step-2-open-ethernet-properties)
  - [Check on Our Computer](#check-on-our-computer)
  - [Obtain IP Addresses Automatically](#obtain-ip-addresses-automatically)
 

----

## 1. Preparation Devices

### Cisco Devices


| Device         | Model                 | Hostname     | Quantity        |
| -------------- | --------------------- | ------------ | --------------- |
| Router         | Cisco 2811            | `R1`         | 1               |
| Switch         | Cisco Catalyst 2960G  | `SW1`        | 1               |
| Switch         | Cisco Catalyst 2960G  | `SW2`        | 1               |
| Computer       | Windows Laptop/PC     | `PC1`, `PC2` | 2 (Recommended) |
| Console Cable  | Cisco Console Cable   | —            | 1               |
| Ethernet Cable | RJ45 Straight-Through | —            | 4               |


In this we will configure the Cisco router as a DHCP Server to automatically assign IP addresses to computers connected to both switches.

---


### Network Topology

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/985a3e46-f9ff-44d4-9444-1c5deec1189f" />


In this we will implement **DHCPv4**, two separate LAN networks, automatic IP assignment, default gateways, VLAN access ports and inter-network routing.


---


### **IP Addressing Table**

| Device | Interface | IP Address                     | Subnet Mask     | Default Gateway |
| ------ | --------- | ------------------------------ | --------------- | --------------- |
| R1     | `Fa0/0`   | `192.168.1.1`                  | `255.255.255.0` | N/A             |
| R1     | `Fa0/1`   | `192.168.2.1`                  | `255.255.255.0` | N/A             |
| SW1    | `VLAN 10` | `192.168.1.2`                  | `255.255.255.0` | `192.168.1.1`   |
| SW2    | `VLAN 20` | `192.168.2.2`                  | `255.255.255.0` | `192.168.2.1`   |
| PC1    | Ethernet  | `192.168.1.10` (DHCP expected) | `255.255.255.0` | `192.168.1.1`   |
| PC2    | Ethernet  | `192.168.2.10` (DHCP expected) | `255.255.255.0` | `192.168.2.1`   |

> **Note:** PC1 and PC2 receive their IP addresses automatically from the DHCP server configured on R1. The actual assigned IP addresses may vary depending on DHCP pool configuration and existing leases.


---


### DHCP Pool Configuration Table

| Setting         | LAN 1            | LAN 2            |
| --------------- | ---------------- | ---------------- |
| Pool Name       | `LAN1`           | `LAN2`           |
| VLAN            | 10               | 20               |
| Network         | `192.168.1.0/24` | `192.168.2.0/24` |
| Subnet Mask     | `255.255.255.0`  | `255.255.255.0`  |
| Start IP        | `192.168.1.10`   | `192.168.2.10`   |
| End IP          | `192.168.1.200`  | `192.168.2.200`  |
| Default Gateway | `192.168.1.1`    | `192.168.2.1`    |
| DNS Server      | `8.8.8.8`        | `8.8.8.8`        |
| Lease Duration  | 1 day            | 1 day            |
| Available IPs   | 191              | 191              |

**Note:** The `.10` addresses will be the first available addresses in each DHCP pool, provided there are no existing leases or IP address conflicts.



---


### Connect the Physical Devices
Connect our devices using the following table:

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| R1     | `Fa0/0`   | SW1         | `Gi0/1`   |
| R1     | `Fa0/1`   | SW2         | `Gi0/1`   |
| SW1    | `Gi0/3`   | PC1         | Ethernet  |
| SW2    | `Gi0/3`   | PC2         | Ethernet  |


#### Cable Type: Copper Straight-Through

**Cable Type:** Copper Straight-Through

| Device                 | Interface | Connected To  |
| ---------------------- | --------- | ------------- |
| Cisco 2811 Router (R1) | `Fa0/0`   | SW1 (`Gi0/1`) |
| Cisco 2811 Router (R1) | `Fa0/1`   | SW2 (`Gi0/1`) |

<img width="1273" height="964" alt="image" src="https://github.com/user-attachments/assets/77a26262-8edf-416e-965e-b4d46a0bbbff" />


This our real port:

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/ae4b4d2c-2bc5-4227-9796-69e56d474ecd" />


| Device                      | Interface / Cable | Connection                                               |
| --------------------------- | ----------------- | -------------------------------------------------------- |
| Cisco Catalyst 2960G Switch | `Gi0/1`           | Connect to Router                                        |
| Cisco Catalyst 2960G Switch | `Gi0/3`           | Connect to Computer                                      |
| Console Cable               | Console Port      | Connect your laptop to the device you want to configure. |

> **Important:** Do not connect **SW1** directly to **SW2**. Keep our devices isolated from the production network to prevent unauthorized DHCP address allocation.


<img width="700" height="700" alt="image" src="https://github.com/user-attachments/assets/5b5e3e68-93d6-47be-a0a8-0f8be0fe154e" />



In real devices connect:

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/dcbf6404-6743-485f-b6db-bfb9621b8ab5" />



----


## 2. Connect to Cisco Devices Using PuTTY


### Step 1: Connect the console cable

Connect our laptop to the router's **console** port.

<img width="512" height="465" alt="image" src="https://github.com/user-attachments/assets/2ee81855-f565-4db5-bad8-babc60118da9" />



### Step 2: Check the COM port
1. Press ``Windows + X``.
2. Open **Device Manager**.
3. Expand **Ports (COM & LPT)**.
4. Check our console cable COM port.

<img width="1331" height="877" alt="image" src="https://github.com/user-attachments/assets/8a8c38e2-22b3-4ee3-9871-dc52637ea70f" />


**Sample:**

<img width="2400" height="1792" alt="image" src="https://github.com/user-attachments/assets/f36bc6c7-4dab-4dd8-9ced-166998da7c9a" />



So in this I see my **Ports (COM & LPT)** is:
````
COM4
````


---


### Step 3: Configure PuTTY

Then open **Putty**, just press `Ctrl + S` and enter:

````
Putty
````

<img width="955" height="882" alt="image" src="https://github.com/user-attachments/assets/50f2bce5-724b-494d-b700-afcb51020c45" />



<img width="600" height="542" alt="image" src="https://github.com/user-attachments/assets/b11dad69-0f6e-4bf3-91ff-2dfe92082376" />


> [!Note]
> In this input **COM** port like what we see in **Devices Manager**.

Then in this after click on **Open** it will show **Router** terminal.

----



### Verify Devices Before Configuration


### On Router R1
````
enable
show version
show ip interface brief
show running-config
show ip dhcp pool
````

On both **Switches**
````
enable
show version
show interfaces status
show vlan brief
show etherchannel summary
show running-config
````


In this expect:
| Device     | Interface Type                       |
| ---------- | ------------------------------------ |
| Router R1  | `FastEthernet0/0`, `FastEthernet0/1` |
| Switch SW1 | `GigabitEthernet0/1–48`              |
| Switch SW2 | `GigabitEthernet0/1–48`              |



> The **Catalyst 2960G-48TC-L** provides **44** copper Gigabit Ethernet ports and four dual-purpose ports.



---

## 3. Configure DHCP Server on Router R1

### Step 1: Basic Configuration
````
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# service dhcp
R1(config)# ip routing
````


### Step 2: Configure FastEthernet0/0 for LAN 1
````
R1(config)# interface fastEthernet 0/0
R1(config-if)# description CONNECT_TO_SW1
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)#
````


| Setting          | Value            |
| ---------------- | ---------------- |
| Interface        | `Fa0/0`          |
| Network          | `192.168.1.0/24` |
| IP Address       | `192.168.1.1`    |
| Subnet Mask      | `255.255.255.0`  |
| Connected Device | `SW1`            |


---

### **Step 3: Configure FastEthernet0/1 for LAN 2**

```
R1(config)# interface fastEthernet 0/1
R1(config-if)# description CONNECT_TO_SW2
R1(config-if)# ip address 192.168.2.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)#
```

| Setting          | Value            |
| ---------------- | ---------------- |
| Interface        | `Fa0/1`          |
| Network          | `192.168.2.0/24` |
| IP Address       | `192.168.2.1`    |
| Subnet Mask      | `255.255.255.0`  |
| Connected Device | `SW2`            |


---




### **Step 4: Configure DHCP Excluded Addresses**

We want the DHCP server to start assigning IP addresses from `.10` and stop at `.200`.

```
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
R1(config)# ip dhcp excluded-address 192.168.1.201 192.168.1.254
R1(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.9
R1(config)# ip dhcp excluded-address 192.168.2.201 192.168.2.254
R1(config)#
```

| Description        | LAN 1               | LAN 2               |
| ------------------ | ------------------- | ------------------- |
| Excluded Range 1   | `192.168.1.1–9`     | `192.168.2.1–9`     |
| Excluded Range 2   | `192.168.1.201–254` | `192.168.2.201–254` |
| DHCP Start IP      | `192.168.1.10`      | `192.168.2.10`      |
| DHCP End IP        | `192.168.1.200`     | `192.168.2.200`     |
| Total Excluded IPs | 63                  | 63                  |
| Available DHCP IPs | 191                 | 191                 |

> [!Note]
> Excluded addresses prevent the DHCP server from assigning IP addresses reserved for routers, switches, servers, and other devices that require static IP addresses.



### **Step 5: Create DHCP Pool LAN1**

```
R1(config)# ip dhcp pool LAN1
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit
R1(config)#
```

### **Step 6: Create DHCP Pool LAN2**

```
R1(config)# ip dhcp pool LAN2
R1(dhcp-config)# network 192.168.2.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.2.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit
R1(config)#
```

### **Step 7: Save Configuration**

```
R1(config)# end
R1# write memory
Building configuration...
[OK]
R1#
```

> **Expected Result:** The running configuration is successfully saved to the startup configuration in NVRAM, ensuring that the DHCP configuration remains available after restarting the router.



-----------



## 4. Configure Switch SW1


Move the **console** cable from **R1** to **SW1**.


### **Step 1: Basic Configuration**

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# no ip domain-lookup
```

### **Step 2: Create VLAN 10**

```
SW1(config)# vlan 10
SW1(config-vlan)# name LAN1
SW1(config-vlan)# exit
SW1(config)#
```

### **Step 3: Configure Interface Connecting to Router**

```
SW1(config)# interface gigabitEthernet 0/1
SW1(config-if)# description CONNECT_TO_R1_FA0/0
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)#
```

### **Step 4: Configure Interface Connecting to PC1**

```
SW1(config)# interface gigabitEthernet 0/3
SW1(config-if)# description CONNECT_TO_PC1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# spanning-tree portfast
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)#
```

### **Step 5: Configure Management IP Address**

```
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)#
```

### **Step 6: Configure Default Gateway**

```
SW1(config)# ip default-gateway 192.168.1.1
```

### **Step 7: Save Configuration**

```
SW1(config)# end
SW1# write memory
Building configuration...
[OK]
SW1#
```

**Configuration Summary**

| Setting              | Value              |
| -------------------- | ------------------ |
| Hostname             | `SW1`              |
| VLAN ID              | `10`               |
| VLAN Name            | `LAN1`             |
| Router Port          | `Gi0/1`            |
| PC1 Port             | `Gi0/3`            |
| Management Interface | `VLAN 10`          |
| Management IP        | `192.168.1.2`      |
| Subnet Mask          | `255.255.255.0`    |
| Default Gateway      | `192.168.1.1`      |
| PortFast             | Enabled on `Gi0/3` |
| BPDU Guard           | Enabled on `Gi0/3` |

> [!Note]
> These commands are presented in real Cisco IOS CLI format. The management interface `VLAN 10` will become operational when VLAN 10 has at least one active port in the forwarding state.

------------




## 5. Configure Switch SW2

Move the console cable from SW1 to SW2.

### **Step 1: Basic Configuration**

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# no ip domain-lookup
```

### **Step 2: Create VLAN 20**

```
SW2(config)# vlan 20
SW2(config-vlan)# name LAN2
SW2(config-vlan)# exit
SW2(config)#
```

### **Step 3: Configure Interface Connecting to Router**

```
SW2(config)# interface gigabitEthernet 0/1
SW2(config-if)# description CONNECT_TO_R1_FA0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)#
```

### **Step 4: Configure Interface Connecting to PC2**

```
SW2(config)# interface gigabitEthernet 0/3
SW2(config-if)# description CONNECT_TO_PC2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# spanning-tree portfast
SW2(config-if)# spanning-tree bpduguard enable
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)#
```

### **Step 5: Configure Management IP Address**

```
SW2(config)# interface vlan 20
SW2(config-if)# ip address 192.168.2.2 255.255.255.0
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)#
```

### **Step 6: Configure Default Gateway**

```
SW2(config)# ip default-gateway 192.168.2.1
```

### **Step 7: Save Configuration**

```
SW2(config)# end
SW2# write memory
Building configuration...
[OK]
SW2#
```

### **Configuration Summary**

| Setting              | Value              |
| -------------------- | ------------------ |
| Hostname             | `SW2`              |
| VLAN ID              | `20`               |
| VLAN Name            | `LAN2`             |
| Router Port          | `Gi0/1`            |
| PC2 Port             | `Gi0/3`            |
| Management Interface | `VLAN 20`          |
| Management IP        | `192.168.2.2`      |
| Subnet Mask          | `255.255.255.0`    |
| Default Gateway      | `192.168.2.1`      |
| PortFast             | Enabled on `Gi0/3` |
| BPDU Guard           | Enabled on `Gi0/3` |

> [!Note]
> The commands are presented in real Cisco IOS CLI format. The management interface `VLAN 20` will become operational when at least one port belonging to VLAN 20 is active and in the STP forwarding state.

----



## 6. Verify DHCP Server on Router R1

### Verify on Router

#### Step 1: Verify Router Interfaces
````
show ip interface brief
````

Expected output:
````
Interface        IP-Address      Status  Protocol
FastEthernet0/0  192.168.1.1     up      up
FastEthernet0/1  192.168.2.1     up      up
````

> Both interfaces must be ``up/up``.



#### Step 2: Verify DHCP Pool
````
show ip dhcp pool
````

Expected configuration:

| Pool      | Network          | Assignable IPs |
| --------- | ---------------- | -------------- |
| `LAN1`    | `192.168.1.0/24` | 191            |
| `LAN2`    | `192.168.2.0/24` | 191            |
| **Total** |                  | **382**        |



#### **Step 3: Verify Assigned IP Addresses**

```
show ip dhcp binding
```

**Example output:**

| IP Address     | Client        | Type      |
| -------------- | ------------- | --------- |
| `192.168.1.10` | PC1 Client ID | Automatic |
| `192.168.2.10` | PC2 Client ID | Automatic |

**Expected Result:** Both PC1 and PC2 successfully receive IP addresses from their respective DHCP pools.

> **Note:** The actual Cisco IOS output displays the client identifier, lease expiration time, and binding type. Assigned IP addresses may vary depending on existing DHCP leases.

-----


### Verify on each Switch

#### **On SW1**
````
show vlan brief
show interfaces status
show ip interface brief
show mac address-table
show running-config
````

Expected VLAN configuration:
````
VLAN  Name       Status    Ports
10    LAN1       active    Gi0/1, Gi0/3
````


#### On SW2
````
show vlan brief
show interfaces status
show ip interface brief
show mac address-table
show running-config
````


Expected VLAN configuration:
````
VLAN  Name       Status    Ports
20    LAN2       active    Gi0/1, Gi0/3
````





-----------



## 7. Configure Windows PC1 and PC2

Perform the following steps on both computers.


Step 1: Open Network Connections

Press ``Windows + R``

Type:
````
ncpa.cpl
````
<img width="447" height="273" alt="image" src="https://github.com/user-attachments/assets/03d63003-7b01-4834-8fb0-7d8b3d7b9517" />


<img width="1397" height="747" alt="image" src="https://github.com/user-attachments/assets/9f948031-2f52-4e84-b8f3-d4a3018f2f5c" />



---

### Step 2: Open Ethernet Properties

``Right-click`` on **Ethernet** → **Properties** → ``Double-click`` on **Internet Protocol Version 4 (TCP/IPv4)**:

<img width="446" height="571" alt="image" src="https://github.com/user-attachments/assets/c5620b2e-086f-4446-8db9-996f65ac8db3" />


In this we **Enable** **DHCP** all:

<img width="492" height="567" alt="image" src="https://github.com/user-attachments/assets/945c1619-03d6-44ef-a4e3-6d6994446ad6" />


Now we completed.


---


### Check on our computer 

In this open **Command Prompt** or **PowerShell**, and type:

````cmd
ipconfig
````

<img width="692" height="777" alt="image" src="https://github.com/user-attachments/assets/6d1c53b9-32c4-4924-89ba-0babe26630f8" />


Now we see we got auto IP.


### Obtain IP Addresses Automatically

Open Command Prompt on **PC1** and **PC2**
````cmd
ipconfig /release "Ethernet"
ipconfig /renew "Ethernet"
ipconfig /all
````


--------------------------------
