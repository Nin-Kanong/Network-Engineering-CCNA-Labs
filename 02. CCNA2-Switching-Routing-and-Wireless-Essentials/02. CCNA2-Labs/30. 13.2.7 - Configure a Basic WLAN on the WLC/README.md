<h1 align="center"> 13.2.7 - Configure a Basic WLAN on the WLC </h1>



----


### Lab Guide

[13.2.7 Packet Tracer - Configure a Basic WLAN on the WLC.docx](https://github.com/user-attachments/files/36278208/13.2.7.Packet.Tracer.-.Configure.a.Basic.WLAN.on.the.WLC.docx)



---


> A **Wireless LAN Controller (WLC)** is a centralized network device used to configure, manage, monitor and secure multiple wireless access points.


> **Lightweight Access Point (LAP)**



----


### Objectives
- Part 1: Monitor the WLC.
- Part 2: Create a Wireless LAN.
- Part 3: Connect a Host to the WLAN.

### Addressing Table

| Device        | Interface    | IP Address           |
| ------------- | ------------ | -------------------- |
| R-1           | G0/0/0       | `172.31.1.1/24`      |
| R-1           | G0/0/1.5     | `192.168.5.1/24`     |
| R-1           | G0/0/1.200   | `192.168.200.1/24`   |
| SW-1          | VLAN 200     | `192.168.200.100/24` |
| LAP-1         | G0           | DHCP                 |
| WLC-1         | Management   | `192.168.200.254/24` |
| Server        | NIC          | `172.31.1.254/24`    |
| Admin PC      | NIC          | `192.168.200.200/24` |
| Wireless Host | Wireless NIC | DHCP                 |

---


### Network Topology


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/a15add29-16b0-4b66-bec7-00f5b53536ae" />



---


## Walkthrough 

<img width="1067" height="652" alt="image" src="https://github.com/user-attachments/assets/0be8528c-e429-419a-bbd7-b8a9d5d0c34e" />



---


### Part 1: Monitor the WLC


#### Connect to the WLC Web Interface.

Open **Admin PC** → **Desktop** → **Web Browser**, Enter the following URL:
````http
https://192.168.200.254
````

Then click **Go**.

<img width="1917" height="607" alt="image" src="https://github.com/user-attachments/assets/7b93cc14-5628-4f73-9702-76dc06b24f99" />


#### Log in to **WLC-1**:


Click **Login** and enter the following credentials:


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/a0daa807-5c61-4571-abd5-a62d7361af4f" />


| Setting       | Value             |
| ------------- | ----------------- |
| Management IP | `192.168.200.254` |
| Username      | `admin`           |
| Password      | `Cisco123`        |

Enter the credentials and click **Login**.

<img width="1917" height="1016" alt="image" src="https://github.com/user-attachments/assets/b2c4c96f-6eea-4591-90dd-bedd33ad10a6" />


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c7dd3830-ce76-4ae7-930f-2c86f85017a2" />


Now it show this.


**The Monitor Summary page provides information about the wireless network and its operational status:**

| Section | Description |
| :--- | :--- |
| **Controller Summary** | WLC identification and system information. |
| **Access Point Summary** | Registered and operational access points. |
| **Client Summary** | Connected wireless clients. |
| **WLAN Summary** | Available wireless LANs. |
| **Radio Summary** | Wireless radio information and status. |
| **Rogue Summary** | Detected unauthorized wireless devices, where supported. |

---




### Part 2: Create a Wireless LAN

In this we will create a new WLAN named **SSID-5**, associate it with VLAN 5 and secure it using WPA2-PSK.



#### Step 1: Create and enable the WLAN


##### Create a new WLAN
On the WLC web interface:
- Click **WLANs** in the top menu.
- Locate the dropdown menu in the upper-right corner.
- Select **Create New**.
- Click **Go**.

<img width="1917" height="686" alt="image" src="https://github.com/user-attachments/assets/bf2583cc-a406-44e7-be52-69dd65864270" />



##### Configure the Profile Name and SSID

Select **WLAN ID 5**:

Enter the following values:

Go to **WLANs → New**.

Enter the following values:

| Field        | Value               |
| ------------ | ------------------- |
| Type         | WLAN                |
| Profile Name | `Floor 2 Employees` |
| SSID         | `SSID-5`            |
| ID           | `5`                 |

Click **Apply** to create the new WLAN.

<img width="1917" height="682" alt="image" src="https://github.com/user-attachments/assets/9d4dbb54-3071-4f79-bac1-570e40836037" />



The **WLANs** Edit page should appear.

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/feee253b-3f41-468a-a582-7757932594b8" />



Then click **Advanced** on the WLANs Edit page, Scroll down to the **FlexConnect** section:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/71a0af49-d72e-4c9e-bb70-a8f291fa6828" />


| Setting                         | Description                                                                                                             |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **FlexConnect Local Switching** | Allows an appropriately configured AP to switch client traffic locally instead of tunneling all client data to the WLC. |
| **FlexConnect Local Auth**      | Allows supported client authentication to be handled locally by a FlexConnect AP.                                       |


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/62f32320-a6b9-469d-a2fb-8c114778f819" />



-----


#### Step 2: Secure the WLAN.

The newly created WLAN must now be protected with WPA2-PSK security.


##### Configure Layer 2 Security.

Navigate to **WLANs** → **WLAN ID 5** → **Security** → **Layer 2**:

| Setting          | Value    |
| ---------------- | -------- |
| Layer 2 Security | ``WPA+WPA2`` |


**Enable WPA2 Policy and PSK**

Under the **WPA Parameters**, configure:

| Setting                                | Value    |
| -------------------------------------- | -------- |
| WPA Policy                             | Disabled |
| WPA2 Policy                            | Enabled  |
| AES Encryption                         | Enabled  |
| Authentication Key Management — 802.1X | Disabled |
| Authentication Key Management — PSK    | Enabled  |

### **c. Configure the pre-shared key.**

| Setting        | Value      |
| -------------- | ---------- |
| PSK Format     | ASCII      |
| Pre-Shared Key | `Cisco123` |

Click **Apply** to save the configuration.


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/b63e32eb-8305-4a54-bf99-aef18f968275" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/2cd4b5e3-19c1-4335-9eb2-80f86c11c9b9" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/0eabe212-bf70-4c2e-b290-dacdaf92c372" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/296897d8-f2b0-46c5-9ead-66d59c2065ea" />


<img width="1917" height="691" alt="image" src="https://github.com/user-attachments/assets/1935a420-db92-4c5f-b104-a065d285ed7a" />



Now w ewas successful.


----



### Part 3: Connect a Host to the WLAN

#### Step 1: Connect to the network and verify connectivity

##### Open PC Wireless

Click on **Wireless Host** → **Desktop** → **PC Wireless**:

<img width="1062" height="836" alt="image" src="https://github.com/user-attachments/assets/0e2130c4-65b3-46e0-8442-42e39d216c5c" />


<img width="821" height="801" alt="image" src="https://github.com/user-attachments/assets/c796b88d-00cd-4508-8b79-e6b7a0937c4a" />



Then enter password:
````
Cisco123
````

<img width="700" height="831" alt="image" src="https://github.com/user-attachments/assets/6e5caab4-154e-41c0-b7da-c42666ba2cbd" />



Then back to our package tracert:

<img width="998" height="680" alt="image" src="https://github.com/user-attachments/assets/5fc841d5-b138-4842-b4d2-2f6d3a79a854" />



Now we see **Wireless Host** was connected to **LAP-1**.



------



##### Verify DHCP addressing

Click on **Wireless Host** → **Desktop** → **IP Configuration**:


<img width="1917" height="691" alt="image" src="https://github.com/user-attachments/assets/8b597a56-f1aa-46b4-97a5-8800d8fb41bd" />



Now we got successful.


---------



#### Now we got successful to solve the lab:


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/646ba5f1-3968-494b-8f3a-f4fd7210d760" />



Now we got successful and got full score.


------
