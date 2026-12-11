<h1 align="center"> 13.1.10 - Configure a Wireless Network </h1>



---


### Lab Guide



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

Click on **Wireless** → **Wireless Security**:

##### Configure WPA2 Personal

















































