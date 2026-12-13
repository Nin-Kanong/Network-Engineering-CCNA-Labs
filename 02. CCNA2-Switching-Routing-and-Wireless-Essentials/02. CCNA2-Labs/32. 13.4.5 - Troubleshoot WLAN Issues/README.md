<h1 align="center"> 13.4.5 - Troubleshoot WLAN Issues </h1> 


---

### Lab Guide


[13.4.5 Packet Tracer - Troubleshoot WLAN Issues.docx](https://github.com/user-attachments/files/36282606/13.4.5.Packet.Tracer.-.Troubleshoot.WLAN.Issues.docx)


----



### Network Topology


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/393793c1-e32f-4b17-acf1-9b10a47de6d5" />


---

## Walkthrough

<img width="1631" height="720" alt="image" src="https://github.com/user-attachments/assets/529bba07-3ea3-4b60-863f-8392acf5d760" />



---


### Part 1: Troubleshoot the Network

#### Step 1: Test connectivity.

##### Test connectivity to the Web Server


On each client, open **Desktop** → **Command Prompt**.


Test the following five wireless devices: Smartphone, Tablet PC, Laptop, Laptop1 and Laptop2.

````
ipconfig /all
ping 203.0.113.78
ping www.netacad.pt
````
Also open Desktop → Web Browser and test both addresses:
````http
http://203.0.113.78
````
````http
http://www.netacad.pt
````

Now we can record the hosts that cannot access the Web Server:

| Device     | Network    | Expected Initial Symptom             |
| ---------- | ---------- | ------------------------------------ |
| Smartphone | Home       | Incorrect DNS and no Internet access |
| Tablet PC  | Home       | No valid IPv4 configuration          |
| Laptop     | Home       | Incorrect DNS and no Internet access |
| Laptop1    | Enterprise | Wireless association fails           |
| Laptop2    | Enterprise | Wireless association fails           |


---


#### Step 2: Investigate issues and record findings

##### Investigate connectivity problems

Use the following troubleshooting reference:

| Symptom                        | What to Investigate                  |
| ------------------------------ | ------------------------------------ |
| IP address is `0.0.0.0`        | DHCP configuration                   |
| IP address is `169.254.x.x`    | DHCP or wireless association failure |
| Cannot ping default gateway    | Local network connectivity           |
| Cannot ping external IP        | WAN or routing connectivity          |
| IP works but domain name fails | DNS configuration                    |
| Wireless network is missing    | WLAN status or AP registration       |
| Wireless authentication fails  | Security mode or credentials         |



##### Complete the troubleshooting table

| Device                        | Network    | Issue                               | Remedy                                          |
| ----------------------------- | ---------- | ----------------------------------- | ----------------------------------------------- |
| Smartphone, Tablet PC, Laptop | Home       | Incorrect DNS                       | Set DNS to `10.100.100.254` on the home router. |
| Tablet PC                     | Home       | Static IP configuration             | Select DHCP.                                    |
| Home Wireless Router          | Home       | Static WAN addressing               | Change Internet connection to DHCP.             |
| WLC-1                         | Enterprise | WLAN VLAN 20 disabled               | Enable `SSID-20`.                               |
| Laptop2                       | Enterprise | Incorrect username                  | Change username to `user2`.                     |
| WLC-1 / Laptop1               | Enterprise | VLAN 10 uses 802.1X rather than PSK | Enable PSK and configure `Cisco123`.            |


> There are six documented problems to investigate and correct.


------



### Part 2: Fix Issues


#### Fix 1: Correct the DNS Server on Home Wireless Router

##### Connect to the Home Wireless Router

Connect **Home Admin** to **Home Wireless Router** use a **Copper Straight-Through** cable:

| Source     | Interface     | Destination          | Interface        |
| ---------- | ------------- | -------------------- | ---------------- |
| Home Admin | ``FastEthernet0`` | Home Wireless Router | ``GigabitEthernet1`` |


<img width="1186" height="535" alt="image" src="https://github.com/user-attachments/assets/95d66883-e726-4cc9-bf2f-9b089757f6db" />


##### Configure Home Admin to use DHCP

**Home Admin** → **Desktop** → **IP Configuration** → **DHCP**:

<img width="1067" height="655" alt="image" src="https://github.com/user-attachments/assets/5277e59c-2353-4f94-b3b1-01ad549e3803" />



##### Access the router management interface


Open **Home Admin** → **Desktop** → **Web Browser**:

````http
https://192.168.0.1
````

| Setting  | Value   |
| -------- | ------- |
| Username | `admin` |
| Password | `admin` |

<img width="1065" height="705" alt="image" src="https://github.com/user-attachments/assets/28ba2d38-51a2-4a85-acd9-10163681cf2b" />


##### Create the DNS Server

Go to b → **Basic Setup** → **Network Setup** → **DHCP Server Settings**:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/6520a41a-5ae5-404d-855b-b42e6de11c0c" />


In this change from **DNS**:
````
10.100.100.250
````
To:
````
10.100.100.254
````

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/4ed4bff5-a5c3-4bf0-b134-67fbcb46a66c" />




##### Renew the DHCP information

On **Home Admin**, **Laptop** and **Smartphone**, open **Command Prompt**, and type:


**On Laptop**:
````cmd
ipconfig /renew
````

<img width="530" height="150" alt="image" src="https://github.com/user-attachments/assets/c795895a-6fe0-4876-ae14-7ebbe3b26fd9" />



**On smartphone:**
````cmd
ipconfig /renew
````
<img width="487" height="172" alt="image" src="https://github.com/user-attachments/assets/11c2a7c5-334d-48a2-804e-db05a23f2432" />


Now we completed fix 1.


----



#### Fix 2: Configure Tablet PC to Use DHCP


##### Open Tablet PC

Click on **Tablet PC** → **Desktop** → **IP Configuration**:

<img width="872" height="547" alt="image" src="https://github.com/user-attachments/assets/a42d151e-c304-4638-9c75-c5a791053a61" />


Now we completed fix 2.


----



#### Fix 3: Configure Home Wireless Router Internet Interface as DHCP


##### Access the Home Wireless Router


Click on **Home Admin** → **Desktop** → **Web Browser**:
````http
https://192.168.0.1
````

| Setting  | Value   |
| -------- | ------- |
| Username | `admin` |
| Password | `admin` |

<img width="868" height="711" alt="image" src="https://github.com/user-attachments/assets/b37a852f-03e0-464f-b792-29aa86bbea7b" />


Then select **Setup** → **Basic Setup** → **Internet Setup**:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/f4da3c01-e350-4934-bc9f-a07ac031b6a4" />



Then chamge from **Static IP** to **Automatic Configuration - DHCP**:

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/09f00155-dc45-416e-8b9d-8a997c371d57" />


Then click **Save Settings**:

<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/5612af81-3e5f-4de7-aa56-24b128eb9345" />




##### Test home network connectivity

On Home Admin, Laptop, Tablet PC and Smartphone:
````cmd
ping 192.168.0.1
````
**Output:**
````
Pinging 192.168.0.1 with 32 bytes of data:

Reply from 192.168.0.1: bytes=32 time=109ms TTL=255
Reply from 192.168.0.1: bytes=32 time=44ms TTL=255
Reply from 192.168.0.1: bytes=32 time=54ms TTL=255
Reply from 192.168.0.1: bytes=32 time=38ms TTL=255

Ping statistics for 192.168.0.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 38ms, Maximum = 109ms, Average = 61ms
````

Now we completed fix 4.

----------



#### Fix 4: Enable WLAN VLAN 20 on WLC-1

##### Connect to WLC-1

Open **Admin PC** → **Desktop** → **Web Browser**:
````http
https://192.168.200.254
````
**Log in using:**

| Setting  | Value      |
| -------- | ---------- |
| Username | `admin`    |
| Password | `Cisco123` |

<img width="1917" height="1026" alt="image" src="https://github.com/user-attachments/assets/06cdc875-e391-4b57-b733-64878c893e92" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/d81da231-fa17-40b6-b5b9-608c6f263649" />


##### Examine the WLANs.

Click **WLANs** in the top menu.

Locate the WLAN with SSID **SSID-20**.

<img width="1917" height="745" alt="image" src="https://github.com/user-attachments/assets/8186c282-da8e-4c78-aae1-f4c0428cd1eb" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/6efcf684-6e7a-46b3-bd80-ab6559686510" />


<img width="1917" height="1037" alt="image" src="https://github.com/user-attachments/assets/e10189bd-04c2-4010-934f-b03999665211" />


<img width="1917" height="720" alt="image" src="https://github.com/user-attachments/assets/fafe4b2d-e86a-46b2-9fe5-84b80f7b40b9" />


Now it was **Enabled**.


Now we completed fix 4.



-----


#### Fix 5: Correct Laptop2 WPA2-Enterprise Authentication

**Laptop2** must use the enterprise RADIUS user account to authenticate to **SSID-20**.

##### Open PC Wireless.
Navigate to **Laptop2** → **Desktop** → **PC Wireless**:

<img width="767" height="815" alt="image" src="https://github.com/user-attachments/assets/97dcc3a8-6628-49cc-bdcd-c847df69b725" />


Select **SSID-20** and click **Advanced Setup**:

<img width="661" height="810" alt="image" src="https://github.com/user-attachments/assets/505e97f6-dade-4360-ae3e-164e767a7989" />


<img width="875" height="802" alt="image" src="https://github.com/user-attachments/assets/4d562a52-d65a-4209-9a3c-dc30e38e243c" />


<img width="700" height="776" alt="image" src="https://github.com/user-attachments/assets/24baddf5-05b9-4116-9560-bc2a6e747980" />


<img width="775" height="775" alt="image" src="https://github.com/user-attachments/assets/7bd42fcb-acbf-4a8b-9c2b-df92f47fb7b3" />



| Setting    | Value             |
| ---------- | ----------------- |
| Login Name | `user2`           |
| Password   | `User2Pass`       |

<img width="691" height="800" alt="image" src="https://github.com/user-attachments/assets/bc489385-36e0-4f4a-ad67-c5470598f2f6" />


<img width="696" height="817" alt="image" src="https://github.com/user-attachments/assets/06aef17c-663e-4170-b4b3-feb2af6bd6f1" />


<img width="677" height="817" alt="image" src="https://github.com/user-attachments/assets/c8bd737e-2698-4780-91bc-34716e3f9c00" />


Then click **Connect to Network**.


Now we completed fix 5.





-----



#### Fix 6: Correct WLAN VLAN 10 Security on WLC-1


**Laptop1** must connect using **WPA2-PSK** instead of **WPA2-Enterprise**.

Access WLC-1 from Admin PC:
````http
https://192.168.200.254
````
**Log in using:**

| Setting  | Value      |
| -------- | ---------- |
| Username | `admin`    |
| Password | `Cisco123` |

<img width="1901" height="1025" alt="image" src="https://github.com/user-attachments/assets/815f5132-07ed-46bb-bb1e-82535109508f" />



##### Open WLAN VLAN 10.

Then click on **WLANs** → **WLAN associated with SSID-10** → **Security** → **Layer 2**:

<img width="1917" height="677" alt="image" src="https://github.com/user-attachments/assets/32ec05b6-7db9-4075-9ed5-d7ae1281d319" />


**SSID-10 - Layer 2 Security**:

| Setting                       | Value         |
| ----------------------------- | ------------- |
| Layer 2 Security              | `WPA+WPA2`    |
| WPA Policy                    | Not specified |
| WPA2 Policy                   | Check |
| AES Encryption                | Check |
| TKIP Encryption               | Not specified |
| Authentication Key Management | `PSK`         |
| PSK Format                    | `ASCII`       |
| Pre-Shared Key                | `Cisco123`    |

WPA Policy, WPA2 Policy, AES, and TKIP selections were not specified in your input.

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/b9088b9b-4438-4966-b668-5769827d0ee8" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/9827697e-f8cb-4b46-bec2-eb975f7f08b1" />



<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/765a1d8c-33fb-46c4-9c65-40463781c0d9" />


Now we completed all fix.


-----



#### Now we got successful to completed the lab:


<img width="1917" height="1075" alt="image" src="https://github.com/user-attachments/assets/d31658a0-1c02-44f9-ac1b-2a2a14702636" />


Now we got full score.


------------------------------


