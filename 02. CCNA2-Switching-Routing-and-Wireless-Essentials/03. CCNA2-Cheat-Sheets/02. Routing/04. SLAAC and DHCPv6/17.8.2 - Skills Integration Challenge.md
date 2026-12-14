<h1 align="center"> 17.8.2 - Skills Integration Challenge </h1>



---


### Lab Guide 



----

### **Addressing Table**

I have organized the information into one table, separating IPv4, IPv6 global addresses, IPv6 link-local addresses, and default gateways.

#### **Router addressing**

| Device  | Interface | IPv4 Address / Prefix | IPv6 Address / Prefix   | IPv6 Link-Local | Default Gateway |
| ------- | --------- | --------------------- | ----------------------- | --------------- | --------------- |
| R1      | G0/0      | —                     | `2001:db8:acad::1/64`   | `fe80::1`       | N/A             |
| R1      | G0/1      | —                     | `2001:db8:acad:1::1/64` | `fe80::1`       | N/A             |
| R1      | G0/2      | —                     | `2001:db8:acad:2::1/64` | `fe80::1`       | N/A             |
| R1      | S0/0/1    | `172.16.1.2/30`       | `2001:db8:2::1/64`      | `fe80::1`       | N/A             |
| Central | S0/0/0    | `209.165.200.226/30`  | `2001:db8:1::1/64`      | `fe80::2`       | N/A             |
| Central | S0/0/1    | `172.16.1.1/30`       | `2001:db8:2::2/64`      | `fe80::2`       | N/A             |

#### **Switch addressing**

| Device | Interface | IPv4 Address | IPv6 Address | Default Gateway |
| ------ | --------- | ------------ | ------------ | --------------- |
| S1     | VLAN 1    | —            | —            | —               |
| S2     | VLAN 1    | —            | —            | —               |
| S3     | VLAN 1    | —            | —            | —               |

#### **End-device addressing**

| Device     | Interface | IPv4 Address / Prefix | IPv6 Address / Prefix   | IPv6 Link-Local | Default Gateway                      |
| ---------- | --------- | --------------------- | ----------------------- | --------------- | ------------------------------------ |
| Staff      | NIC       | —                     | `2001:db8:acad::2/64`   | `fe80::2`       | `fe80::1`                            |
| Sales      | NIC       | —                     | `2001:db8:acad:1::2/64` | `fe80::2`       | `fe80::1`                            |
| IT         | NIC       | —                     | `2001:db8:acad:2::2/64` | `fe80::2`       | `fe80::1`                            |
| Web        | NIC       | `64.100.0.3/29`       | `2001:db8:cafe::3/64`   | `fe80::3`       | IPv4: `64.100.0.1` / IPv6: `fe80::1` |
| DNS Server | NIC       | `64.100.0.2/29`       | `2001:db8:cafe::2/64`   | Not provided    | IPv4: `64.100.0.1` / IPv6: `fe80::1` |

------


## walkthrough

<img width="1163" height="532" alt="image" src="https://github.com/user-attachments/assets/f913eafb-2bf1-4bad-9ec6-7c5a91f8232e" />



-----


### Confiugre R1

Click router **R1** -> Select **CLI** -> Press **Enter**.



#### Basic router configuration
````
Router> enable
Router# configure terminal
````

**Set hostname**:
````
Router(config)# hostname R1
````

**Disable DNS lookup**:
````
R1(config)# no ip domain-lookup
````


**Encrypt plaintext passwords**:
````
R1(config)# service password-encryption
````


**Require minimum password length of 10**:
````
R1(config)# security passwords min-length 10
````

**Set encrypted privileged EXEC password**:
````
R1(config)# enable secret Ciscoenpa55
````

**Configure warning banner**:
````
R1(config)# banner motd #Warning: Unauthorized access is prohibited!#
````


---


#### Configure login blocking
In this it requires blocking a login for three minutes after four failed attempts within two minutes.

````
R1(config)# login block-for 180 attempts 4 within 120
````


#### Configure the console password
````
R1(config)# line console 0
R1(config-line)# password Ciscoconpa55
R1(config-line)# login
R1(config-line)# exec-timeout 5 0
R1(config-line)# exit
````

#### Enable IPv6 routing
````
R1(config)# ipv6 unicast-routing
````

This enables R1 to route IPv6 traffic between the department networks.



#### Configure Staff interface G0/0
The Staff network uses ``192.168.0.0/25``.


````
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.0.1 255.255.255.128
R1(config-if)# ipv6 address 2001:db8:acad::1/64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown
R1(config-if)# exit
````



#### Configure Sales interface G0/1

The Sales network uses ``192.168.0.128/26``.
````
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 192.168.0.129 255.255.255.192
R1(config-if)# ipv6 address 2001:db8:acad:1::1/64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown
R1(config-if)# exit
````



#### Configure IT interface G0/2

The IT network uses ``192.168.0.192/27``.

````
R1(config)# interface gigabitEthernet 0/2
R1(config-if)# ip address 192.168.0.193 255.255.255.224
R1(config-if)# ipv6 address 2001:db8:acad:2::1/64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown
R1(config-if)# exit
````


> The three router interfaces are now configured.


---



#### Configure SSH on R1

In this it require remote access.

**First, configure the domain name:**
````
R1(config)# ip domain-name CCNA-lab.com
````


**Create the administrator account:**
````
R1(config)# username Admin1 privilege 15 secret Admin1pa55
````





**Generate the RSA key:**
````
R1(config)# crypto key generate rsa general-keys modulus 1024
````

If Packet Tracer asks for the modulus size, enter:
````
1024
````


**Configure VTY lines for SSH:**
````
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exec-timeout 5 0
R1(config-line)# exit
R1(config) end
````



Then check it:
````
R1# show ip interface brief
````

**Output:**
````

Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.0.1     YES manual up                    up 
GigabitEthernet0/1     192.168.0.129   YES manual up                    up 
GigabitEthernet0/2     192.168.0.193   YES manual up                    up 
Serial0/0/0            unassigned      YES unset  administratively down down 
Serial0/0/1            172.16.1.2      YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
````



````
R1# show ipv6 interface brief
````

**Outoput:**
````
R1#show ipv6 int brief 
GigabitEthernet0/0         [up/up]
    FE80::1
    2001:DB8:ACAD::1
GigabitEthernet0/1         [up/up]
    FE80::1
    2001:DB8:ACAD:1::1
GigabitEthernet0/2         [up/up]
    FE80::1
    2001:DB8:ACAD:2::1
Serial0/0/0                [administratively down/down]
    unassigned
Serial0/0/1                [up/up]
    FE80::1
    2001:DB8:2::1
Vlan1                      [administratively down/down]
    unassigned
````

> **Note**: If S0/0/1 is already configured and up/up, leave it alone.




> [!Note]
> If its configuration is missing, use:
````
R1# configure terminal
R1(config)# interface serial 0/0/1
R1(config-if)# ip address 172.16.1.2 255.255.255.252
R1(config-if)# ipv6 address 2001:db8:2::1/64
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# no shutdown
R1(config-if)# exit
````


#### Save R1 configuration
````
R1# copy running-config startup-config
````


> Press **Enter** when asked for the destination filename.


---

### Configure switches S1, S2, and S3

All three switches require:
- Hostname.
- VLAN 1 management IP.
- Default gateway.
- Disable DNS lookup.
- Enable secret.
- Console password.
- Five-minute timeout.
- Password encryption.


#### Configure Switch S1 (Staff)
Click **S1** -> Select CLI -> Press **Enter**.

Then enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# no ip domain-lookup
S1(config)# service password-encryption
S1(config)# enable secret Ciscoenpa55
````


**Configure VLAN 1 management interface**:
````
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.0.2 255.255.255.128
S1(config-if)# no shutdown
S1(config-if)# exit
````


**Configure default gateway**:
````
S1(config)# ip default-gateway 192.168.0.1
````

**Configure console security**:
````
S1(config)# line console 0
S1(config-line)# password Ciscoconpa55
S1(config-line)# login
S1(config-line)# exec-timeout 5 0
S1(config-line)# exit
````


**Configure VTY timeout**:
````
S1(config)# line vty 0 15
S1(config-line)# exec-timeout 5 0
S1(config-line)# login
S1(config-line)# exit
S1(config)# end
S1# copy running-config startup-config
````

---------------



#### Configure Switch S2 (Sales)
Click **S2** → **CLI** → press **Enter**.

Enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname S2
S2(config)# no ip domain-lookup
S2(config)# service password-encryption
S2(config)# enable secret Ciscoenpa55
````


**Configure VLAN 1**:
````
S2(config)# interface vlan 1
S2(config-if)# ip address 192.168.0.130 255.255.255.192
S2(config-if)# no shutdown
S2(config-if)# exit
````


**Configure default gateway**:
````
S2(config)# ip default-gateway 192.168.0.129
````


**Configure console**:
````
S2(config)# line console 0
S2(config-line)# password Ciscoconpa55
S2(config-line)# login
S2(config-line)# exec-timeout 5 0
S2(config-line)# exit
````


**Configure VTY**:
````
S2(config)# line vty 0 15
S2(config-line)# exec-timeout 5 0
S2(config-line)# login
S2(config-line)# exit
S2(config)# end
S2# copy running-config startup-config
````


----



#### Configure Switch S3 (IT)
Click **S3** → **CLI** → press **Enter**.

Enter:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname S3
S3(config)# no ip domain-lookup
S3(config)# service password-encryption
S3(config)# enable secret Ciscoenpa55
````


**Configure VLAN 1**:
````
S3(config)# interface vlan 1
S3(config-if)# ip address 192.168.0.194 255.255.255.224
S3(config-if)# no shutdown
S3(config-if)# exit
````


**Configure default gateway**;
````
S3(config)# ip default-gateway 192.168.0.193
````


**Configure console**:
````
S3(config)# line console 0
S3(config-line)# password Ciscoconpa55
S3(config-line)# login
S3(config-line)# exec-timeout 5 0
S3(config-line)# exit
````


**Configure VTY**
````
S3(config)# line vty 0 15
S3(config-line)# exec-timeout 5 0
S3(config-line)# login
S3(config-line)# exit
S3(config)# end
S3# copy running-config startup-config
````


-------





### Configure the three PCs

#### Configure Staff PC
- Click on **Staff**.
- Click **Staff**.
- Select **Desktop**.
- Open **IP Configuration**.
- Under IPv4 Configuration, select **Static**.
- Enter the following values:

**IPv4 Configuration - Staff**:
| Field           | Value             |
| --------------- | ----------------- |
| IPv4 Address    | `192.168.0.3`     |
| Subnet Mask     | `255.255.255.128` |
| Default Gateway | `192.168.0.1`     |
| DNS Server      | `64.100.0.2`      |

**IPv6 Configuration - Staff**:

| Field              | Value              |
| ------------------ | ------------------ |
| IPv6 Address       | `2001:db8:acad::2` |
| Prefix Length      | `64`               |
| Link Local Address | `fe80::2`          |
| Default Gateway    | `fe80::1`          |
| DNS Server         | `2001:db8:cafe::2` |

<img width="1022" height="710" alt="image" src="https://github.com/user-attachments/assets/caf3072f-4ae5-45fb-810b-3b02c45b3568" />



----


#### Configure Sales PC
- Click on **Sales**.
- Select **Desktop**.
- Open **IP Configuration**.
- Under IPv4 Configuration, select **Static**.
- Enter the following values:

**IPv4 Configuration - Sales**:

| Field           | Value             |
| --------------- | ----------------- |
| IPv4 Address    | `192.168.0.131`   |
| Subnet Mask     | `255.255.255.192` |
| Default Gateway | `192.168.0.129`   |
| DNS Server      | `64.100.0.2`      |

**IPv6 Configuration - Sales**:

| Field              | Value                |
| ------------------ | -------------------- |
| IPv6 Address       | `2001:db8:acad:1::2` |
| Prefix Length      | `64`                 |
| Link Local Address | `fe80::2`            |
| Default Gateway    | `fe80::1`            |
| DNS Server         | `2001:db8:cafe::2`   |

<img width="1021" height="700" alt="image" src="https://github.com/user-attachments/assets/b7ac90ef-12d5-4433-bdfa-c03981986973" />




----



#### Configure IT PC

- Click on **IT**.
- Select **Desktop**.
- Open **IP Configuration**.
- Under IPv4 Configuration, select **Static**.
- Enter the following values:

**IPv4 Configuration - IT**:

| Field           | Value             |
| --------------- | ----------------- |
| IPv4 Address    | `192.168.0.195`   |
| Subnet Mask     | `255.255.255.224` |
| Default Gateway | `192.168.0.193`   |
| DNS Server      | `64.100.0.2`      |

**IPv6 Configuration - IT**:

| Field              | Value                |
| ------------------ | -------------------- |
| IPv6 Address       | `2001:db8:acad:2::2` |
| Prefix Length      | `64`                 |
| Link Local Address | `fe80::2`            |
| Default Gateway    | `fe80::1`            |
| DNS Server         | `2001:db8:cafe::2`   |

<img width="1017" height="752" alt="image" src="https://github.com/user-attachments/assets/9a44ab3e-d114-48f6-baad-9ffeb036864c" />



Now we completed all configuration.


----


#### Now we got successful 


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d736f0f0-f7a8-4af2-a905-360e5fe19e34" />



Now we got full score.



---------------
