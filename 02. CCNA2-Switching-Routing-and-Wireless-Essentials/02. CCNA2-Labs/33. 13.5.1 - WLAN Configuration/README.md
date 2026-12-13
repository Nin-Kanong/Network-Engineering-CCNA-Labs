<h1 align="center"> WLAN Configuration </h1>


---
 
### Lab Guide

[13.5.1 Packet Tracer - WLAN Configuration.docx](https://github.com/user-attachments/files/36291057/13.5.1.Packet.Tracer.-.WLAN.Configuration.docx)



---


### **Addressing Table**

| Device               | Interface  | IP Address           |
| -------------------- | ---------- | -------------------- |
| Home Wireless Router | Internet   | DHCP                 |
| Home Wireless Router | LAN        | `192.168.6.1/27`     |
| RTR-1                | G0/0/0.2   | `192.168.2.1/24`     |
| RTR-1                | G0/0/0.5   | `192.168.5.1/24`     |
| RTR-1                | G0/0/0.100 | `192.168.100.1/24`   |
| RTR-1                | G0/0/1     | `10.6.0.1/24`        |
| SW1                  | VLAN 200   | `192.168.100.100/24` |
| LAP-1                | G0         | DHCP                 |
| WLC-1                | Management | `192.168.100.254/24` |
| RADIUS Server        | NIC        | `10.6.0.254/24`      |
| Home Admin           | NIC        | DHCP                 |
| Enterprise Admin     | NIC        | `192.168.100.200/24` |
| Web Server           | NIC        | `203.0.113.78/24`    |
| DNS Server           | NIC        | `10.100.100.252`     |
| Laptop               | NIC        | DHCP                 |
| Tablet PC            | Wireless0  | DHCP                 |
| Smartphone           | Wireless0  | DHCP                 |
| Wireless Host 1      | Wireless0  | DHCP                 |
| Wireless Host 2      | Wireless0  | DHCP                 |

-----



### **WLAN Information**

| WLAN         | SSID       | Authentication  | Username    | Password     |
| ------------ | ---------- | --------------- | ----------- | ------------ |
| Home Network | `HomeSSID` | WPA2-Personal   | N/A         | `Cisco123`   |
| WLAN VLAN 2  | `SSID-2`   | WPA2-Personal   | N/A         | `Cisco123`   |
| WLAN VLAN 5  | `SSID-5`   | WPA2-Enterprise | `userWLAN5` | `userW5pass` |

> **Note:** It is not good practice to reuse passwords as done in this activity. Passwords have been reused to make it easier to work through the tasks.


----


### Objectives

In this activity, you will configure both a wireless home router and a WLC-based network. You will implement both WPA2-PSK and WPA2-Enterprise security.

*   Configure a home router to provide Wi-Fi connectivity to a variety of devices.
*   Configure WPA2-PSK security on a home router.
*   Configure interfaces on a WLC.
*   Configure WLANs on a WLC.
*   Configure WPA2-PSK security on a WLAN and connect hosts to WLAN.
*   Configure WPA2-Enterprise on a WLAN and connect hosts to the WLAN.
*   Verify connectivity WLAN connectivity.


---


## Walkthrough



<img width="1245" height="692" alt="image" src="https://github.com/user-attachments/assets/590eb75c-f3ec-4cca-8e29-05b9ad2a8f10" />


---


### Part 1: Configure a Home Wireless Router.



#### Step 1: Change DHCP settings


Open the Home Wireless Router
- Click **Home Wireless Router**.
- Select the **GUI** tab.
- Open **Setup** → **Basic Setup**.



Under Network Setup, configure:

| Setting     | Value             |
| ----------- | ----------------- |
| Router IP   | `192.168.6.1`     |
| Subnet Mask | `255.255.255.224` |
| DHCP Server | Enabled           |


> The subnet mask ``/27`` means the home network is ``192.168.6.0/27``.

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/167b8987-6646-47bd-9b90-8299b084c43d" />


Then click **Save Settings**.

Under DHCP Server Settings:

| Setting                 | Value            |
| ----------------------- | ---------------- |
| Starting IP Address     | `192.168.6.3`    |
| Maximum Number of Users | `20`             |
| Static DNS 1            | `10.100.100.252` |

----


##### Configure the Internet interface
Under Internet Setup:

| Setting                  | Value                            |
| ------------------------ | -------------------------------- |
| Internet Connection Type | `Automatic Configuration – DHCP` |

Click **Save Settings** to apply the configuration.


<img width="1917" height="1050" alt="image" src="https://github.com/user-attachments/assets/39637114-3b1b-4d2c-af30-2f33443c1a98" />



<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/1c36a0ce-7ff5-413f-93a3-752976d64e0a" />



---


#### Step 2: Configure the Wireless LAN

Click on **Wireless** → **Basic Wireless Settings**:


**Configure the 2.4 GHz wireless network:**
| Setting             | Value        |
| ------------------- | ------------ |
| Network Name (SSID) | `HomeSSID`   |
| Network Mode        | Keep default |
| Radio Band          | `2.4 GHz`    |
| Standard Channel    | `6`          |
| SSID Broadcast      | Enabled      |



<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/c6682b1a-3e4d-4477-9380-a24aef7a7e18" />



Then scroll down and click **Save Settings** to apply the configuration.


---



#### Step 3: Configure Wireless Security

Click on **Wireless** → **Wireless Security**:

Then configure:

| Setting       | Value           |
| ------------- | --------------- |
| Security Mode | `WPA2 Personal` |
| Encryption    | `AES`           |
| Passphrase    | `Cisco123`      |

Click **Save Settings** to apply the configuration.

<img width="1917" height="1036" alt="image" src="https://github.com/user-attachments/assets/3b866c7d-d515-4331-8679-a47369b97624" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/83e189b9-e11f-4a3c-882a-2206534e4f6c" />



##### Change the router administration password

Click on **Administration** → **Management**, then change the router password to:
````
Cisco123
````

Then click **Save Settings**.

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/a40c6bdf-240c-4980-97b5-ef65a576c77a" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/0fc9af0c-ea6e-48e0-9f82-fc1caa8a8d2b" />



----



#### Step 4: Connect Home Wireless Clients

##### Connect Laptop
- Click **Laptop**.
- Open **Desktop** → **PC Wireless**.
- Select the **Connect** tab.
- Click **Refresh**.

<img width="905" height="881" alt="image" src="https://github.com/user-attachments/assets/b111fabe-48a1-4322-9ae4-19faed6381c5" />


- Select ``HomeSSID``.
- Click **Connect**.


<img width="687" height="811" alt="image" src="https://github.com/user-attachments/assets/eccd5172-cc49-4853-9d95-8d16ee04e894" />


Then enter:
````
Cisco123
````
<img width="687" height="822" alt="image" src="https://github.com/user-attachments/assets/492aadd4-e401-4e65-ad5e-cdac181d916c" />


Then click **Connect**.

<img width="1232" height="671" alt="image" src="https://github.com/user-attachments/assets/eedbf337-3198-4112-95c8-3ffb022eff98" />


Then back to **Packet Tracer**:


<img width="1230" height="656" alt="image" src="https://github.com/user-attachments/assets/76b64841-d5cb-4dd0-9caf-0f183f3e46ed" />


Now we see it was connected to **Home Wireless Router**.

---

##### Connect Tablet PC

Click **Tablet PC** -> **Config** -> Select the wireless interface, Configure the wireless network:

| Setting          | Value      |
| ---------------- | ---------- |
| SSID             | `HomeSSID` |
| Authentication   | `WPA2-PSK` |
| Passphrase       | `Cisco123` |
| IP Configuration | `DHCP`     |

<img width="1917" height="772" alt="image" src="https://github.com/user-attachments/assets/9ffa06e4-cfbe-4a25-b41d-b79ebc48ca54" />


Then back to **Packet Tracer**:


<img width="1246" height="636" alt="image" src="https://github.com/user-attachments/assets/6c248bc4-4edf-4742-aea8-a6a004ba8378" />


Now we see it was connected to **Home Wireless Router**.

---



##### Connect Smartphone

Click **Tablet PC** -> **Config** -> Select the wireless interface, Configure the wireless network:

| Setting          | Value      |
| ---------------- | ---------- |
| SSID             | `HomeSSID` |
| Authentication   | `WPA2-PSK` |
| Passphrase       | `Cisco123` |
| IP Configuration | `DHCP`     |

<img width="1917" height="787" alt="image" src="https://github.com/user-attachments/assets/db1f183a-eb26-48a5-be49-8aa4431180b2" />


Then back to **Packet Tracer**:

<img width="1235" height="642" alt="image" src="https://github.com/user-attachments/assets/259caf1c-682a-4a10-8e18-5e7e95139dd1" />


Now we see it was connected to **Home Wireless Router**.

----






### Part 2: Configure a WLC Controller Network


#### Step 1: Access the WLC

Use **Enterprise Admin**.
- Click **Enterprise Admin**.
- Open **Desktop** → **Web Browser**.
- Enter:

````http
https://192.168.100.254
````
Then login with:

| Field | Value |
| :--- | :--- |
| **Username** | ``admin`` |
| **Password** | ``Cisco123`` |

<img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/43e4b33f-bfec-4b61-8754-c5d715938234" />



----


#### Step 2: Configure VLAN Interfaces
We must create two interfaces on the WLC:
- WLAN 2
- WLAN 5


##### Create WLAN 2
Click on **Controller** → **Interfaces**:


<img width="1912" height="811" alt="image" src="https://github.com/user-attachments/assets/d03360eb-f89c-4a59-b685-c31de9db1add" />



Then enter:
| Setting | Value |
| :--- | :--- |
| **Interface name** | ``WLAN 2`` |
| **VLAN ID** | ``2`` |


Then click **Apply**.

<img width="1917" height="845" alt="image" src="https://github.com/user-attachments/assets/0d768871-be42-4a87-bb25-5757dd3d4b9c" />



Then configure:

| Setting             | Value           |
| ------------------- | --------------- |
| Interface Name      | `WLAN 2`        |
| VLAN Identifier     | `2`             |
| Port Number         | `1`             |
| IP Address          | `192.168.2.254` |
| Netmask             | `255.255.255.0` |
| Gateway             | `192.168.2.1`   |
| Primary DHCP Server | `192.168.2.1`   |

Then click **Apply**.

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/01e329ed-ac49-4620-b699-37e60110490b" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/d5d0488f-c1e7-4c1c-98e6-4ea08a9f2320" />



---


##### Create WLAN 5

Click on **Controller** → **Interfaces**:

<img width="1917" height="705" alt="image" src="https://github.com/user-attachments/assets/14a326bb-3842-4f29-b04e-412a0c8ac4de" />


Then enter:
| Setting | Value |
| :--- | :--- |
| **Interface name** | ``WLAN 5`` |
| **VLAN ID** | ``5`` |

<img width="1917" height="717" alt="image" src="https://github.com/user-attachments/assets/5d3683bb-0098-4973-8595-810e62d762bf" />


Then click **Apply**.



Then configure:

| Setting             | Value           |
| ------------------- | --------------- |
| Interface Name      | `WLAN 5`        |
| VLAN Identifier     | `5`             |
| Port Number         | `1`             |
| IP Address          | `192.168.5.254` |
| Netmask             | `255.255.255.0` |
| Gateway             | `192.168.5.1`   |
| Primary DHCP Server | `192.168.5.1`   |

Then click **Apply**.

<img width="1901" height="1077" alt="image" src="https://github.com/user-attachments/assets/2e390d84-65e7-4fd7-a1c7-2db9c6ca0291" />


<img width="1912" height="1035" alt="image" src="https://github.com/user-attachments/assets/6c5f9aab-d57c-437b-bb10-093dd0acd994" />


<img width="1917" height="720" alt="image" src="https://github.com/user-attachments/assets/b3c6d0de-14d2-482b-9c56-7d61ed71d931" />


Now we got successful to create both.


----



#### Step 3: Configure the Internal DHCP Scope

Click **Controller** → **Internal DHCP Server** → **DHCP Scope**, then click **New...**:

<img width="1917" height="765" alt="image" src="https://github.com/user-attachments/assets/3da56cb0-dac7-42a5-b1b7-57ddc5a6c3eb" />


Then enter the scope name:
````
management
````
And click **Apply**.

<img width="1901" height="740" alt="image" src="https://github.com/user-attachments/assets/2fad7c30-15bd-4e46-875d-82847e3bc6ed" />



Then select the new scope and configure:

| Setting            | Value             |
| ------------------ | ----------------- |
| Scope Name         | `management`      |
| Pool Start Address | `192.168.100.235` |
| Pool End Address   | `192.168.100.245` |
| Network            | `192.168.100.0`   |
| Netmask            | `255.255.255.0`   |
| Default Routers    | `192.168.100.1`   |

Enable the scope and click **Apply**.

<img width="1911" height="747" alt="image" src="https://github.com/user-attachments/assets/91a9a46a-6e0b-4132-9463-e379488b2898" />



<img width="1917" height="952" alt="image" src="https://github.com/user-attachments/assets/824a55bf-1420-4e93-9a42-d4c9919b9575" />


Now we completed.


----



#### Step 4: Configure External Servers


##### Configure the RADIUS Server

Click on **Security** → **AAA** → **RADIUS** → **Authentication**, then click **New...**


<img width="1917" height="902" alt="image" src="https://github.com/user-attachments/assets/d59f3892-e958-47f7-84e3-cc3b9c0a0a94" />


Then configure:

| Setting               | Value        |
| --------------------- | ------------ |
| Server Index          | `1`          |
| Server Address        | `10.6.0.254` |
| Shared Secret         | `RadiusPW`   |
| Confirm Shared Secret | `RadiusPW`   |

Click **Apply**.

<img width="1917" height="902" alt="image" src="https://github.com/user-attachments/assets/82f0da21-ed06-4780-b15a-779de5e8f5a7" />


<img width="1917" height="906" alt="image" src="https://github.com/user-attachments/assets/3da8d342-a4d2-4f49-a74d-375f519533a9" />


Now we see it.

---



##### Configure the SNMP Server

**Management** → **SNMP** → **Trap Receivers**, then click **New...**:

<img width="1917" height="847" alt="image" src="https://github.com/user-attachments/assets/b01dbc76-06ca-4fda-86c8-f84b3873d068" />


Configure:

| Setting        | Value        |
| -------------- | ------------ |
| Community Name | `WLAN`       |
| IP Address     | `10.6.0.254` |

Click **Apply**.

<img width="1917" height="751" alt="image" src="https://github.com/user-attachments/assets/a59849df-20e6-4aed-b409-2b94621efec8" />


<img width="1917" height="773" alt="image" src="https://github.com/user-attachments/assets/b6a41377-2b4d-42c4-af64-3bcd5dfda60d" />


Now we completed.


----



#### Step 5: Create the WLANs

We will create two wireless networks with different security methods.

| Setting        | WLAN 2            | WLAN 5            |
| -------------- | ----------------- | ----------------- |
| Profile        | `Wireless VLAN 2` | `Wireless VLAN 5` |
| SSID           | `SSID-2`          | `SSID-5`          |
| ID             | `2`               | `5`               |
| Interface      | `WLAN 2`          | `WLAN 5`          |
| Security       | `WPA2-PSK`        | `WPA2-Enterprise` |
| Authentication | `PSK`             | `802.1X`          |



##### Create WLAN 2 – WPA2 Personal

**WLANs** → select **Create New** → **Go**:

<img width="1917" height="557" alt="image" src="https://github.com/user-attachments/assets/b4c728b0-1c32-4b78-a2f9-de70a48c70eb" />



Enter the following settings:

| Setting      | Value             |
| ------------ | ----------------- |
| Profile Name | `Wireless VLAN 2` |
| SSID         | `SSID-2`          |
| ID           | `2`               |

Click **Apply**.

<img width="1917" height="717" alt="image" src="https://github.com/user-attachments/assets/86cf3500-6d5f-4eb7-8742-a7300a0005ed" />


<img width="1917" height="1065" alt="image" src="https://github.com/user-attachments/assets/7fa0c152-72a5-4312-abeb-a2d88f35cadf" />



Then click on **Security**​ -> Select **Layer 2**:

| Setting                       | Value      |
| ----------------------------- | ---------- |
| Layer 2 Security              | `WPA+WPA2` |
| WPA2 Policy                   | Enabled    |
| Authentication Key Management | `PSK`      |
| Passphrase                    | `Cisco123` |
| AES Encryption                | Enabled    |

Keep **AES Encryption** enabled.

<img width="1916" height="1051" alt="image" src="https://github.com/user-attachments/assets/36c2e7a5-b144-4394-b2cd-e63ced1e5110" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/15f919cb-2095-4c88-b8ba-3e567cb31529" />


<img width="1917" height="1070" alt="image" src="https://github.com/user-attachments/assets/470117c3-c878-469b-93bf-227f3d96e9a9" />



Then click on **Advanced tab**:

<img width="1907" height="1055" alt="image" src="https://github.com/user-attachments/assets/dbe22a2f-639c-431f-a5a5-8648485f4fec" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/b3448635-3ded-4659-aa2c-d7b1d5be4699" />


----



##### Create WLAN 5 – WPA2 Enterprise

**WLANs** → **Create New** → **Go**:

<img width="1917" height="726" alt="image" src="https://github.com/user-attachments/assets/f0aa4ac9-9c24-4a4a-af86-1bcb8a9f665e" />



Enter the following settings:

| Setting      | Value             |
| ------------ | ----------------- |
| Profile Name | `Wireless VLAN 5` |
| SSID         | `SSID-5`          |
| ID           | `5`               |

Click **Apply**.

<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/2068a6b3-187c-4a94-a39e-934babd139be" />






**Configure WLAN 5 - WPA2 Enterprise**:

**General Tab**:

Configure:
- Enable the WLAN.
- Set Interface/Interface Group to `WLAN 5`.

<img width="1917" height="840" alt="image" src="https://github.com/user-attachments/assets/a90572d9-4f6d-496a-baec-b5f5ab9c48b5" />



**Security** Tab → **Layer 2**:

Configure:

| Setting                       | Value      |
| ----------------------------- | ---------- |
| Layer 2 Security              | `WPA+WPA2` |
| WPA2 Policy                   | Enabled    |
| Authentication Key Management | `802.1X`   |


<img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/3c6a7c27-7205-42c8-a19d-ba29ced92d7f" />



**AAA Servers Tab**:

Under the WLAN's Security settings, select the RADIUS authentication server:

| Setting                      | Value        |
| ---------------------------- | ------------ |
| RADIUS Authentication Server | `10.6.0.254` |

Click **Apply** to save the configuration.

<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/1bc30c9c-10a2-49d5-b1c2-6953dee09e3b" />


<img width="1917" height="865" alt="image" src="https://github.com/user-attachments/assets/87f7cdf8-2ead-46d9-bd84-8c434f7c3dc6" />



Go to **Advanced tab**:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/97ad3170-a99a-4c5b-ae49-139ed3371ee1" />



-----



#### Step 6: Connect Wireless Hosts

##### Connect Wireless Host 1 to WLAN 2
- Click **Wireless Host 1**.
- Open **Desktop** → **PC Wireless**.
- Select **Connect**.
- Click **Refresh**.
- Select ``SSID-2``.
- Click **Connect**.
- Enter the WPA2-PSK password:
````
Cisco123
````

<img width="707" height="817" alt="image" src="https://github.com/user-attachments/assets/328e70f0-7324-4d06-83c8-910e5b44a0e6" />


<img width="650" height="797" alt="image" src="https://github.com/user-attachments/assets/4b046621-3c83-4df9-8af9-9da5f279aff0" />



<img width="671" height="810" alt="image" src="https://github.com/user-attachments/assets/5b9f3e43-476e-412a-a6d5-9d9d481c68e9" />



Then back to packet tracer:

<img width="1250" height="657" alt="image" src="https://github.com/user-attachments/assets/bd70466a-d828-4ec6-8554-2ba40f6a5b4d" />


Now we see **Wireless Host 1** was connected to **LAP-1**.

---


##### Connect Wireless Host 2 to WLAN 5
- Click **Wireless Host 2**.
- Open **Desktop** → **PC Wireless**.
- Select **Connect**.
- Click **Refresh**.
- Select ``SSID-5``.
- Click **Connect**.


Enter the enterprise authentication credentials:

| Setting  | Value             |
| -------- | ----------------- |
| SSID     | `SSID-5`          |
| Security | `WPA2-Enterprise` |
| Username | `userWLAN5`       |
| Password | `userW5pass`      |

Click **Connect**.


<img width="797" height="870" alt="image" src="https://github.com/user-attachments/assets/d23fe54c-6b1e-4717-8584-aa8ac82c326f" />



<img width="652" height="792" alt="image" src="https://github.com/user-attachments/assets/9b6782aa-42e1-4f2d-997b-88a204d6b613" />


<img width="635" height="802" alt="image" src="https://github.com/user-attachments/assets/0dfb8a32-b343-498a-aa51-846f5fa9cae1" />


<img width="640" height="785" alt="image" src="https://github.com/user-attachments/assets/46564da3-b869-4920-8bdd-b7425e017ebc" />


<img width="608" height="785" alt="image" src="https://github.com/user-attachments/assets/1648f4b0-3266-4146-beb1-32071999e2a6" />


<img width="637" height="807" alt="image" src="https://github.com/user-attachments/assets/ad12d3b2-93ad-4221-b658-9ef912ff60ee" />


<img width="595" height="792" alt="image" src="https://github.com/user-attachments/assets/e9bb872b-790c-4bbc-aab3-0d3112d9e155" />


<img width="661" height="796" alt="image" src="https://github.com/user-attachments/assets/ead8717e-07d7-4cef-b3ad-b959fcb4c351" />



Then click **Connect to Network**.

<img width="685" height="837" alt="image" src="https://github.com/user-attachments/assets/1009df93-1969-4be2-812a-0ef11eb4f3eb" />


Now we got successful.



--------


#### Now we got successful to completed the lab:


<img width="1916" height="1078" alt="image" src="https://github.com/user-attachments/assets/a6510b26-8860-4a09-810a-7b93da84d2bf" />



Now we got full score.

--------------------
