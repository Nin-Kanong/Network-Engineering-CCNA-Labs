<h1 align="center"> 13.3.12 - Configure a WPA2 Enterprise WLAN on the WLC </h1>


---



### Labn Guide

[13.3.12 Packet Tracer - Configure a WPA2 Enterprise WLAN on the WLC.docx](https://github.com/user-attachments/files/36279563/13.3.12.Packet.Tracer.-.Configure.a.WPA2.Enterprise.WLAN.on.the.WLC.docx)


---


### Network Topology


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/9e3f1012-f13b-4531-8dcf-67e96e79755a" />



---



### **Addressing Table**

| Device             | Interface  | IP Address           |
| ------------------ | ---------- | -------------------- |
| R-1                | G0/0/0.5   | `192.168.5.1/24`     |
| R-1                | G0/0/0.200 | `192.168.200.1/24`   |
| R-1                | G0/0/1     | `172.31.1.1/24`      |
| SW-1               | VLAN 200   | `192.168.200.100/24` |
| LAP-1              | G0         | DHCP                 |
| WLC-1              | Management | `192.168.200.254/24` |
| RADIUS/SNMP Server | NIC        | `172.31.1.254/24`    |
| Admin PC           | NIC        | `192.168.200.200/24` |

----


## Walkthrough

<img width="1236" height="667" alt="image" src="https://github.com/user-attachments/assets/14456d3e-392f-4116-9c38-0bb71c8b49f5" />


---


#### Part 1: Create a New WLAN

##### Access the WLC Web Interface

Click on **Admin PC** → **Desktop** → **Web Browser**, then enter:
````http
https://192.168.200.254
````
Click **Login**:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/a8300332-2400-4f7d-b6d4-cc3d53779c37" />



| Setting  | Value      |
| -------- | ---------- |
| Username | `admin`    |
| Password | `Cisco123` |

<img width="1917" height="1001" alt="image" src="https://github.com/user-attachments/assets/b412dc9b-5ea3-4fa8-b437-0e9ed5a85ccc" />


##### Navigate to Interfaces
Click **Controller** → **Interfaces**:

<img width="1917" height="1050" alt="image" src="https://github.com/user-attachments/assets/c5eb4958-a3fe-4131-a854-9abe9dbef19e" />


<img width="1917" height="753" alt="image" src="https://github.com/user-attachments/assets/c47112af-0466-418b-a6f4-611cd3083b4f" />


Now we see this.



##### Create a New Interface

Click **New...** in the upper-right corner:

<img width="1917" height="940" alt="image" src="https://github.com/user-attachments/assets/775f484f-868d-4abb-84f8-208ac0fa482c" />


Enter the following configuration:

| Setting        | Value    |
| -------------- | -------- |
| Interface Name | `WLAN-5` |
| VLAN ID        | `5`      |

Click **Apply** to create the new interface.

<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/48ee9071-bac1-45f6-9ff9-70fa4050342b" />


##### Configure the Physical Port Number
Set the port number to ``1``:



##### **Configure Interface IP Addressing.**

Under **Interfaces → Edit → WLAN-5**, enter the following configuration:

| Setting             | Value           |
| ------------------- | --------------- |
| VLAN Identifier     | `5`             |
| Port Number         | `1`             |
| IP Address          | `192.168.5.254` |
| Netmask             | `255.255.255.0` |
| Gateway             | `192.168.5.1`   |
| Primary DHCP Server | `192.168.5.1`   |

Click **Apply** to save the WLAN-5 dynamic interface configuration.

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/2e8a7906-4c80-40c4-8639-33373c8636bc" />


<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/27e8f751-e6b3-4690-a7ea-21e00bcd862c" />


<img width="1917" height="1036" alt="image" src="https://github.com/user-attachments/assets/8c00b973-f015-43a3-9b0c-8c62a060ba78" />


> ``192.168.5.254`` is the WLC dynamic interface address, not the default gateway for wireless clients.



----



#### Step 2: Configure the WLC to Use a RADIUS Server

RADIUS provides centralized authentication for users connecting to the enterprise wireless network.


##### Navigate to Security

Click **Security** → **AAA** → **RADIUS** → **Authentication**:

<img width="1917" height="932" alt="image" src="https://github.com/user-attachments/assets/a9a3f193-63db-480b-96ac-b0d703fa9e91" />



Under **RADIUS Authentication → New**, enter the following configuration:

| Setting               | Value              |
| --------------------- | ------------------ |
| Server Index          | `1` (if available) |
| Server IP Address     | `172.31.1.254`     |
| Shared Secret Format  | ASCII              |
| Shared Secret         | `Cisco123`         |
| Confirm Shared Secret | `Cisco123`         |
| Port Number           | `1812` (default)   |
| Server Status         | Enabled            |

Leave all other settings unchanged and click **Apply**.

<img width="1915" height="892" alt="image" src="https://github.com/user-attachments/assets/61f6ee94-0b19-42c5-84e5-b849a31ada9f" />


<img width="1917" height="965" alt="image" src="https://github.com/user-attachments/assets/800bb8aa-1cf5-4493-9cc3-893e6aac5a68" />




**Understanding the RADIUS Authentication Process:**

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/9ff1d4cd-18cd-403f-8ef7-466c3ef62088" />


----


#### Step 3: Create a New WLAN

##### Navigate to WLANs

Click **WLANs** → **Create New** → **Go**:

<img width="1917" height="597" alt="image" src="https://github.com/user-attachments/assets/ba9f26d1-dca6-4f40-8a51-a8191be08b2a" />


**Configure the WLAN Profile:**

| Setting      | Value               |
| ------------ | ------------------- |
| Type         | WLAN                |
| Profile Name | `Floor 2 Employees` |
| SSID         | `SSID-5`            |
| ID           | `5`                 |

Click **Apply** to create the WLAN profile.

<img width="1917" height="647" alt="image" src="https://github.com/user-attachments/assets/07f33c8c-49f3-4e9d-9a66-560bbbcf5a35" />



<img width="1917" height="1052" alt="image" src="https://github.com/user-attachments/assets/507d3410-4e38-4991-b08a-959221e67543" />


<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/851336f9-c6b9-4ac5-a6bf-300989c9ee2c" />



-----



#### Step 4: Configure WLAN Security


##### Open WLAN ID 5
Navigate to **WLANs** → **5 (Floor 2 Employees)**:

<img width="1915" height="1050" alt="image" src="https://github.com/user-attachments/assets/f6e50e37-22a8-46e1-9d5f-d6b38ad15c6f" />



Then go to **Security** → **Layer 2**:

| Setting          | Value    |
| ---------------- | -------- |
| Layer 2 Security | WPA+WPA2 |

**Configure WPA2-Enterprise and 802.1X:**

Under **WPA+WPA2 Parameters**, configure:

| Setting         | Value     |
| --------------- | --------- |
| WPA Policy      | Unchecked |
| WPA2 Policy     | Checked   |
| AES Encryption  | Checked   |
| TKIP Encryption | Unchecked |

Under **Authentication Key Management**, configure:

| Setting | Value    |
| ------- | -------- |
| 802.1X  | Enabled  |
| PSK     | Disabled |

Click **Apply** to save the configuration.

<img width="1912" height="1077" alt="image" src="https://github.com/user-attachments/assets/c4392fb7-6717-4a00-9cbe-167e07850730" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/9c34bb1c-eaa5-426e-9d9a-ddaf06b494e0" />



> **Note:** WPA2-Enterprise uses 802.1X authentication with a RADIUS server instead of a shared Wi-Fi password.


##### Assign the RADIUS Authentication Server
Navigate to **Security** → **AAA Servers**:

Under **Authentication Servers**, configure:

| Setting  | Value          |
| -------- | -------------- |
| Server 1 | `172.31.1.254` |

Select the previously configured RADIUS server from the **Server 1** dropdown menu.

Leave all other servers unchanged and click **Apply**.


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/befcedba-4b61-4a01-b06c-ac004cc6d392" />


<img width="1917" height="1057" alt="image" src="https://github.com/user-attachments/assets/1e729d96-87f1-45bf-9731-d92e64fe76db" />



-----


### Part 2: Configure a DHCP Scope and SNMP



#### Step 1: Configure a DHCP Scope


In this after we configue in above then click on **Controller** -> **Interfaces**:


<img width="1917" height="805" alt="image" src="https://github.com/user-attachments/assets/653db8b7-f630-415b-aaf0-585f7b7ed1ef" />


**Configure the Primary DHCP Server**

Under **Interfaces → Management**, change the Primary DHCP Server address to the WLC management IP.

| Setting             | Value             |
| ------------------- | ----------------- |
| IP Address          | `192.168.200.254` |
| Netmask             | `255.255.255.0`   |
| Gateway             | `192.168.200.1`   |
| Primary DHCP Server | `192.168.200.254` |

Click **Apply → OK**.

> **Important:** Only change the **Primary DHCP Server** field. Leave all other management interface settings unchanged.

<img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/5f7b2ed8-7f55-4bb8-96c1-9962b43536b8" />


<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/99522a69-d2d8-47fd-86d7-ec83054b8fb4" />



Then go to **Controller** → **Internal DHCP Server** → **DHCP Scope**, and click **New...**:

<img width="1917" height="870" alt="image" src="https://github.com/user-attachments/assets/d6bd3468-76b3-4436-95bf-9b41b60b186f" />



Thhen enter scope name:
````
Wired Management
````
Then click **Apply**.

<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/f79805c8-323f-43fb-9184-df8707b21b81" />




##### Configure DHCP Scope Addressing
Click the newly created **Wired Management** scope:

<img width="1636" height="707" alt="image" src="https://github.com/user-attachments/assets/00bd9b1f-0415-43cd-a755-1cb40f0fbead" />


Enter the following information:

| Setting            | Value              |
| ------------------ | ------------------ |
| Scope Name         | `Wired Management` |
| Pool Start Address | `192.168.200.240`  |
| Pool End Address   | `192.168.200.249`  |
| Network            | `192.168.200.0`    |
| Netmask            | `255.255.255.0`    |
| Default Routers    | `192.168.200.1`    |
| Status             | Enabled            |

Keep the remaining settings at their existing defaults and click **Apply**.

<img width="1917" height="842" alt="image" src="https://github.com/user-attachments/assets/d2d3f289-ac73-4b40-a8f1-60dce0933984" />


<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/9ca1b62e-b1f0-40ed-9259-dcd01a294429" />



----


#### Step 2: Configure SNMP

**SNMP (Simple Network Management Protocol)** allows network administrators to monitor devices and receive notifications about network events.


##### Navigate to Management

On the **WLC GUI**, click **Management** → **SNMP**, then click **Trap Receivers** → **New**:


<img width="1917" height="900" alt="image" src="https://github.com/user-attachments/assets/fdde98fa-d02a-4387-a43c-fd445e429c0e" />


**Configure SNMP Trap Receiver:**

| Setting        | Value                  |
| -------------- | ---------------------- |
| Community Name | `WLAN_SNMP`            |
| IP Address     | `172.31.1.254`         |
| Status         | Enabled (if available) |

Click **Apply** to save the configuration.


<img width="1917" height="720" alt="image" src="https://github.com/user-attachments/assets/f657de90-af54-4e76-814e-e684aec17629" />


> **Purpose:** Allows the WLC to send SNMP trap notifications to the SNMP server for network monitoring and event alerts.


----


### Part 3: Connect Hosts to the Network


#### Step 1: Configure a Host to Connect to the Enterprise Network


##### Open PC Wireless

Click on **Wireless Host** → **Desktop** → **PC Wireless**, Click **Profiles** → **New** and enter the profile name:
````
WLC NET
````
<img width="1016" height="912" alt="image" src="https://github.com/user-attachments/assets/30089561-6062-4de1-a8a8-1c6d69aec7cf" />


<img width="296" height="182" alt="image" src="https://github.com/user-attachments/assets/2699d5c3-ba3c-4e35-b399-e511c77bcc02" />



<img width="786" height="812" alt="image" src="https://github.com/user-attachments/assets/72aedb67-aecd-4140-996c-b933273765f5" />


Then verify the following configuration:

| Setting       | Value     |
| ------------- | --------- |
| Profile Name  | `WLC NET` |
| Wireless SSID | `SSID-5`  |

Verify the SSID and click **Next**.

**Note:** If `SSID-5` is missing, verify that LAP-1 has obtained its management IP address and successfully registered with WLC-1.


<img width="777" height="806" alt="image" src="https://github.com/user-attachments/assets/a2de3150-34dc-4786-8790-76250955293d" />



Then select **Obtain Network Settings Automatically (DHCP)**:

<img width="801" height="821" alt="image" src="https://github.com/user-attachments/assets/2a307052-8bfa-4862-beba-98fc257d58f7" />


<img width="687" height="806" alt="image" src="https://github.com/user-attachments/assets/55992e60-7f45-4861-a139-1c4bef9ea31c" />



Then enter:

| Setting              | Value       |
| -------------------- | ----------- |
| Authentication       | PEAP        |
| Login Name           | `user1`     |
| Password             | `User1Pass` |
| Server Name          | Leave empty |
| Certificate          | Trust Any   |
| Inner Authentication | TOKEN CARD  |

<img width="715" height="862" alt="image" src="https://github.com/user-attachments/assets/a482c0c7-a16c-42b9-a563-6ac136371fa2" />




Then after completed all, click **Save**:

<img width="815" height="850" alt="image" src="https://github.com/user-attachments/assets/1e4ac161-a296-443b-9021-6d18201a00d2" />



Then click **Connect to Network**:

<img width="761" height="807" alt="image" src="https://github.com/user-attachments/assets/83633042-7cb4-42bc-b219-dca41a14af8a" />


<img width="912" height="855" alt="image" src="https://github.com/user-attachments/assets/bffb0ce2-0b26-477a-ae46-b1fe8c9b1f49" />


Now we got successful to connected to the access point.



-----


#### Now we completed the lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/6fb50a3e-e145-49a1-8e19-d1a4a317cf0e" />


Now we got full score.


-----------------
