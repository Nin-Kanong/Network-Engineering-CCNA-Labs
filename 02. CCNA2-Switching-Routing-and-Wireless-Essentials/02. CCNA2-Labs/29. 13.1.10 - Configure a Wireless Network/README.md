<h1 align="center"> 13.1.10 - Configure a Wireless Network </h1>



---


### Lab Guide

[13.1.10 Packet Tracer - Configure a Wireless Network.docx](https://github.com/user-attachments/files/36277446/13.1.10.Packet.Tracer.-.Configure.a.Wireless.Network.docx)


---


### Objectives
- Connect to a wireless router

- Configure the wireless router

- Connect a wired device to the wireless router

- Connect a wireless device to the wireless router

- Add an AP to the network to extend wireless coverage

- Update default router settings


----


### Network Topology


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/20f77a61-e352-46f1-83cb-6f826ec9c800" />


---



## Walkthrough


<img width="1160" height="636" alt="image" src="https://github.com/user-attachments/assets/43b6caf2-44b3-41a0-8a08-e6b2d0434594" />


---


### Part 1: Connect to a Wireless Router

#### Step 1: Connect Admin to WR


##### Select the Ethernet cable

Click on **Connections** → **Copper Straight-Through**:


**Connect Admin to WR**:






---


#### Step 2: Configure Admin to use DHCP.

Click on **Admin** -> **Desktop** -> **IP Configuration**:

<img width="1071" height="672" alt="image" src="https://github.com/user-attachments/assets/1004f15b-00cf-4340-b469-93457f0b89e4" />


Now we got new IP:

| Setting         | Value           |
| --------------- | --------------- |
| IP Address      | `192.168.0.100` |
| Subnet Mask     | `255.255.255.0` |
| Default Gateway | `192.168.0.1`   |
| DNS Server      | `0.0.0.0`       |



#### Step 3: Connect to the WR Web Interface.

Click on **Admin** → **Desktop** → **Web Browser**, Then enter the router IP address:
````http
http://192.168.0.1
````

<img width="1067" height="400" alt="image" src="https://github.com/user-attachments/assets/33100f2b-b747-416e-9273-378f0b35e8dc" />


After completed click **Go**, then enter the default login credentials:

| Setting           | Value         |
| ----------------- | ------------- |
| Router IP Address | `192.168.0.1` |
| Username          | `admin`       |
| Password          | `admin`       |

<img width="305" height="177" alt="image" src="https://github.com/user-attachments/assets/997f6a28-7206-4690-a5ce-7a6a2e004a5a" />


Now we see this:
<img width="1911" height="1055" alt="image" src="https://github.com/user-attachments/assets/b17b0142-5d53-40d6-8cfc-093513f3f7fe" />



Then go to **Setup** → **Basic Setup** → **Network Setup**, then check the following DHCP settings:
| Setting                 | Expected Value                |
| ----------------------- | ----------------------------- |
| Router IP               | `192.168.0.1`                 |
| Subnet Mask             | `255.255.255.0`               |
| DHCP Server             | Enabled                       |
| Start IP Address        | `192.168.0.100`               |
| Maximum Number of Users | 50                            |
| DHCP Range              | `192.168.0.100–192.168.0.149` |

<img width="1912" height="1062" alt="image" src="https://github.com/user-attachments/assets/20e78b4c-7d78-47ea-b268-6c69aaddde94" />


----


#### Step 4: Configure the Internet Port of WR.

##### Change the Internet connection type.

Go to **Setup** → **Basic Setup** → **Internet Setup**, then change from:
````
Automatic Configuration - DHCP
````
To:
````
Static IP
````


Then configure the Internet interface, by just go to **Setup** → **Basic Setup** → **Internet Setup**:

Enter the following values exactly.

| Setting             | Value             |
| ------------------- | ----------------- |
| Connection Type     | Static IP         |
| Internet IP Address | `209.165.200.225` |
| Subnet Mask         | `255.255.255.252` |
| Default Gateway     | `209.165.200.226` |
| DNS 1               | `209.165.201.1`   |



<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/56447ea3-ddf4-4ff2-bfcf-88ef8168da39" />



Then scroll down and click **Save Settings** to apply the configuration:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/30916704-0197-4cda-b929-a5b6a8dae782" />



Now we completed.

---


##### Verify Internet connectivity

Open **Admin** → **Desktop** → **Web Browser**, enter:
````http
http://www.cisco.pka
````

<img width="1915" height="725" alt="image" src="https://github.com/user-attachments/assets/88b79e1f-aff7-416e-b177-fc5d383fc833" />



<img width="1916" height="710" alt="image" src="https://github.com/user-attachments/assets/837470eb-e368-4e3a-a30e-7d4441bd13f2" />


Now we see this it successful.


---



### Part 2: Configure the Wireless Settings
In this we will configure the ``2.4 GHz`` wireless network and protect it with WPA2 Personal security.



#### Step 1: Configure the WR SSID.


On **Admin**, open the browser:
````http
http://192.168.0.1
````
<img width="1006" height="441" alt="image" src="https://github.com/user-attachments/assets/b27381f4-3596-41f8-9490-d39cc59b9eaf" />


Login using ``admin`` / ``admin``:

<img width="1012" height="716" alt="image" src="https://github.com/user-attachments/assets/a3583b05-69d0-4ccf-9889-c19278047005" />


Then go to **Wireless** → **Basic Wireless Settings**, and Configure the following settings:



**Configure the 2.4 GHz network:**

| Setting             | Value                 |
| ------------------- | --------------------- |
| Network Mode        | `Auto` |
| Network Name (SSID) | `aCompany`            |
| Standard Channel    | `6 - 2.437 GHz`       |
| Channel Width       | Keep existing setting |
| SSID Broadcast      | Enabled (Default)     |

**5 GHz Wireless Networks**:

| Setting           | Value    |
| ----------------- | -------- |
| First 5 GHz Band  | Disabled |
| Second 5 GHz Band | Disabled |

<img width="1912" height="1030" alt="image" src="https://github.com/user-attachments/assets/2e078433-ecaa-4803-8131-d8647821e948" />


Click **Save Settings** to apply the configuration:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/c71f2442-e7b0-46d1-b837-6c769f7aa180" />


----


#### Step 2: Configure Wireless Security Settings.

Click on **Wireless** → **Wireless Security**.

##### Configure WPA2 Personal

Under the **2.4 GHz** section, enter:

| Setting       | Value         |
| ------------- | ------------- |
| Security Mode | WPA2 Personal |
| Encryption    | AES           |
| Passphrase    | `Cisco123!`   |


Click **Save Settings**.

<img width="1907" height="1051" alt="image" src="https://github.com/user-attachments/assets/aa41fd9b-0753-4e37-98f8-f64c664944af" />


<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/341200b5-15db-4ffc-b4db-1a6cc7095373" />



---



#### Connect the Wireless Clients


##### Connect Laptop1

Navigate to **Laptop1** → **Desktop** → **PC Wireless** → **Connect** and click **Refresh**:

<img width="1127" height="807" alt="image" src="https://github.com/user-attachments/assets/dded8023-d853-4fc7-bf8f-06d3d8f3333a" />


Select `aCompany` and click **Connect**.

| Setting             | Value       |
| ------------------- | ----------- |
| Network Name (SSID) | `aCompany`  |
| Channel             | `6`         |
| Signal              | Strong      |
| Pre-Shared Key      | `Cisco123!` |

Enter the **Pre-Shared Key** and click **Connect** to establish the wireless connection.

<img width="1032" height="862" alt="image" src="https://github.com/user-attachments/assets/a6dd4908-109a-4ec0-9ec7-6b5f412f858d" />


<img width="785" height="792" alt="image" src="https://github.com/user-attachments/assets/908b9a2a-80a7-4b1b-a38c-4778b1225d62" />



Then back to package tracert:

<img width="1205" height="631" alt="image" src="https://github.com/user-attachments/assets/d64cd806-5210-48bd-ba7d-acf733eb204c" />


Now we see **Laptop1** was connected wift.


---



##### Connect Laptop2

Repeat the same procedure:

**Laptop2 → Desktop → PC Wireless → Connect → aCompany**, and click **Refresh**:

<img width="685" height="800" alt="image" src="https://github.com/user-attachments/assets/e21b9ed0-a09d-440c-93e5-be44284000eb" />


<img width="730" height="800" alt="image" src="https://github.com/user-attachments/assets/66879d55-6312-45ad-93c7-e3ea14b4ef4d" />


| Setting          | Value       |
| ---------------- | ----------- |
| SSID             | `aCompany`  |
| Channel          | `6`         |
| Pre-Shared Key   | `Cisco123!` |
| IP Configuration | DHCP        |


<img width="760" height="815" alt="image" src="https://github.com/user-attachments/assets/10918f3c-8d53-4eef-89dc-05b638a5cc55" />


Then back to package tracert:


<img width="1192" height="645" alt="image" src="https://github.com/user-attachments/assets/b3d122db-3adb-41b6-af84-1d0df6633cd6" />


Now we see **Laptop2** was connected wift.

----




### Part 3: Connect Wireless Clients to an Access Point

An Access Point extends wireless coverage by connecting wireless clients to the existing wired LAN.

The AP does not need to provide a separate DHCP service because WR already performs that function.


#### Step 1: Configure the Access Point

##### Connect AP to WR

Select **Connections** → **Copper Straight-Through**:

| Source | Interface | Destination | Interface         |
| ------ | --------- | ----------- | ----------------- |
| AP     | Port 0    | WR          | GigabitEthernet 2 |




##### Open AP configuration

Navigate to **AP** → **Config** → **INTERFACE** → **Port 1**:



##### **Configure the wireless interface:

**AP - Port 1 Configuration**:

| Setting         | Value       |
| --------------- | ----------- |
| Port Status     | On          |
| SSID            | `aCompany`  |
| Channel         | `1`         |
| Authentication  | WPA2-PSK    |
| Pass Phrase     | `Cisco123!` |
| Encryption Type | AES         |

<img width="1917" height="656" alt="image" src="https://github.com/user-attachments/assets/95560013-ac4a-4de3-8017-6682958b1e05" />




**Why do WR and AP use different channels?**

> The ``2.4 GHz`` band has overlapping channels. Channels 1, 6 and 11 are commonly used as non-overlapping channels with 20 MHz channel widths.

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/2d2ee921-d17f-4576-9682-3c02a6ad1d88" />


---


#### Step 2: Connect the Wireless Clients

##### Open Laptop3.
Navigate to **Laptop3** → **Desktop** → **PC Wireless** → **Connect**:

<img width="800" height="845" alt="image" src="https://github.com/user-attachments/assets/b9cacf30-7527-4557-8503-796efadc5092" />



Then select **aCompany on Channel 1:**

<img width="791" height="812" alt="image" src="https://github.com/user-attachments/assets/39dcdb34-9210-4df6-8db8-c7c16bbdd6c0" />


Then enter password:
````
Cisco123!
````
<img width="685" height="800" alt="image" src="https://github.com/user-attachments/assets/d39201d2-1d16-4fd5-acd7-66f4535e2913" />



Then back to package tracert:

<img width="1228" height="685" alt="image" src="https://github.com/user-attachments/assets/0571bb5e-00b1-4bb2-91c4-5fdb055a4ceb" />



Now we see **Laptop3** was connected **AP**.

**How Laptop3 accesses the Internet:**

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/9ef2bac4-73cd-40a8-bd67-33ad07dadf79" />



-----



### Part 4: Other Administrative Tasks


#### Step 1: Change the WR Access Password

##### Access WR


On **Admin**, go to **Web Browser** then enter:
````http
http://192.168.0.1
````
Then enter password:
| Field | Value |
| :--- | :--- |
| **Username** | ``admin`` |
| **Password** | ``admin`` |

<img width="1917" height="881" alt="image" src="https://github.com/user-attachments/assets/c99140a7-bd68-481a-9e22-37777ea6cbf1" />



Go to **Administration** → **Management**, then change the router password:

Under **Administration → Management**, enter:

| Setting           | Value   |
| ----------------- | ------- |
| Router Password   | `cisco` |
| Re-enter Password | `cisco` |

Click **Save Settings** at the bottom of the router page.


<img width="1911" height="1060" alt="image" src="https://github.com/user-attachments/assets/869e56ce-c844-46a6-8111-4767eeada436" />


<img width="1917" height="1057" alt="image" src="https://github.com/user-attachments/assets/c338fc03-195f-4041-b893-85aa11ccda48" />


When prompted, enter:

| Field | Value |
| :--- | :--- |
| **Username** | ``admin`` |
| **Password** | ``cisco`` |


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/31ba2854-4524-4229-8141-b651f9ed321a" />


Click **OK** → **Continue**:

<img width="1917" height="935" alt="image" src="https://github.com/user-attachments/assets/df5f8ce3-ccac-4638-b85c-490f6a466d54" />


---


then back to **Setup** → **Basic Setup** → **Internet Setup**:

Go to **Setup → Basic Setup → Internet Setup**.

Enter the following configuration:

| Setting             | Value             |
| ------------------- | ----------------- |
| Connection Type     | Static IP         |
| Internet IP Address | `209.165.200.225` |
| Subnet Mask         | `255.255.255.252` |
| Default Gateway     | `209.165.200.226` |
| DNS 1               | `209.165.201.1`   |

Scroll down and click **Save Settings**.

<img width="1791" height="1070" alt="image" src="https://github.com/user-attachments/assets/9fdf50ff-96fc-4b58-ac3e-5804c7084824" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/9e0e8648-768d-414a-9711-da15355c54ed" />



---


#### Step 2: Change the DHCP Address Range in WR.

In this we will change the internal network from:
````ip
192.168.0.0/24
````
To:
````ip
192.168.50.0/24
````


##### Navigate to Network Setup.
On **Admin**'s browser, select **Setup** → **Basic Setup** → **Network Setup**:

**Change the Router IP address**:

Enter the following configuration:

| Setting     | Value           |
| ----------- | --------------- |
| IP Address  | `192.168.50.1`  |
| Subnet Mask | `255.255.255.0` |


**DHCP Server Settings:**

| Setting          | Value            |
| ---------------- | ---------------- |
| DHCP Server      | Enabled          |
| Start IP Address | `192.168.50.100` |
| Maximum Users    | `50`             |
| Static DNS 1     | `209.165.201.1`  |

Leave all other settings unchanged and click **Save Settings**.

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/4120108d-e593-4e13-9adc-763f3b890770" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/093562d6-a8bb-4645-be7a-0339e4595aec" />



Scroll down and click **Save Settings**:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/77f12994-da81-4925-8be3-166a3ef673a2" />


After saving, the browser may display ``Request Timeout``.

<img width="1917" height="523" alt="image" src="https://github.com/user-attachments/assets/85350e6a-180f-4776-ad7d-de9c614e4703" />



--------



##### Renew Admin's IP address.

Navigate to **Admin** → **Desktop** → **Command Prompt**, then enter:
````cmd
ipconfig /renew
````

<img width="760" height="332" alt="image" src="https://github.com/user-attachments/assets/428ca8f6-addd-43e9-97fa-214ad33fd20b" />



Then verify:
````
ipconfig /all
````

<img width="867" height="777" alt="image" src="https://github.com/user-attachments/assets/e4cbdd31-4b19-40be-983e-39baa8d8b374" />



##### Renew IP addresses on all laptops.
**On Laptop1:**

````cmd
ipconfig /renew
````
<img width="685" height="342" alt="image" src="https://github.com/user-attachments/assets/c2b65e45-4701-47ce-a605-a4d1de240404" />



**On Laptop2:**
````cmd
ipconfig /renew
````
<img width="593" height="295" alt="image" src="https://github.com/user-attachments/assets/4189672e-0c9d-4a9f-8144-56df57590551" />



**On Laptop3:**
````cmd
ipconfig /renew
````

<img width="821" height="517" alt="image" src="https://github.com/user-attachments/assets/b20bd3a3-db40-4a23-8ca7-0be2a0ef4218" />




Now we completed the lab.

------



#### Now we got successful to completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/008c8f97-76dd-43b2-aa58-400175d92056" />



Now we got full score.





------------



