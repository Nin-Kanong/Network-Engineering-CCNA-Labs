<h1 align="center"> 11.6.1 - Switch Security Configuration </h1>


---

### Lab Guide

[11.6.1 Packet Tracer - Switch Security Configuration.docx](https://github.com/user-attachments/files/36179489/11.6.1.Packet.Tracer.-.Switch.Security.Configuration.docx)


---



### **VLAN Table**

| Switch | VLAN Number | VLAN Name  | Port Membership  | Network           |
| ------ | ----------- | ---------- | ---------------- | ----------------- |
| SW-1   | 10          | Admin      | `F0/1`, `F0/2`   | `192.168.10.0/24` |
| SW-1   | 20          | Sales      | `F0/10`          | `192.168.20.0/24` |
| SW-1   | 99          | Management | `F0/24`          | `192.168.99.0/24` |
| SW-1   | 100         | Native     | `G0/1`, `G0/2`   | None              |
| SW-1   | 999         | BlackHole  | All unused ports | None              |
| SW-2   | 10          | Admin      | `F0/1`, `F0/22`  | `192.168.10.0/24` |
| SW-2   | 20          | Sales      | `F0/10`          | `192.168.20.0/24` |
| SW-2   | 99          | Management | `F0/24`          | `192.168.99.0/24` |
| SW-2   | 100         | Native     | None             | None              |
| SW-2   | 999         | BlackHole  | All unused ports | None              |

---



### Objectives
- **Part 1**: Create a Secure Trunk

- **Part 2**: Secure Unused Switchports

- **Part 3**: Implement Port Security

- **Part 4**: Enable DHCP Snooping

- **Part 5**: Configure Rapid PVST PortFast and BPDU Guard

----




## Walkthrough

<img width="1227" height="556" alt="image" src="https://github.com/user-attachments/assets/34dd1c57-5d4a-408e-ada3-ada4a0e9c0fd" />


---


### Step 1: Create a Secure Trunk.

> A secure trunk should use static trunk mode, disable Dynamic Trunking Protocol (DTP) and use a dedicated native VLAN instead of the default VLAN 1.


#### Connect the G0/2 ports of the two access layer switches.

Select **Connections** → **Copper Cross-Over**:

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| SW-1   | `Gi0/2`   | SW-2        | `Gi0/2`   |

> **Note:** An automatically selected compatible Ethernet cable will also work on supported devices.

<img width="1206" height="597" alt="image" src="https://github.com/user-attachments/assets/d133ece7-1ee6-414e-9297-90c74a08b271" />



#### Configure G0/1 and G0/2 as static trunks.
On **SW-1**:
````
SW-1> enable
SW-1# configure terminal
SW-1(config)# interface range gigabitEthernet 0/1 - 2
SW-1(config-if-range)# switchport mode trunk
````


On **SW-2**:
````
SW-2> enable
SW-2# configure terminal
SW-2(config)# interface range gigabitEthernet 0/1 - 2
SW-2(config-if-range)# switchport mode trunk
````



#### Disable DTP negotiation on both switches.
On **SW-1**:
````
SW-1(config-if-range)# switchport nonegotiate
SW-1(config-if-range)# exit
````



On **SW-2**:
````
SW-2(config-if-range)# switchport nonegotiate
SW-2(config-if-range)# exit
````





#### Create VLAN 100 and name it Native.
On **SW-1**:
````
SW-1(config)# vlan 100
SW-1(config-vlan)# name Native
SW-1(config-vlan)# exit
````




On **SW-2**:
````
SW-2(config)# vlan 100
SW-2(config-vlan)# name Native
SW-2(config-vlan)# exit
````






#### Configure all trunk ports to use VLAN 100 as the native VLAN.
On **SW-1**:
````
SW-1(config)# interface range gigabitEthernet 0/1 - 2
SW-1(config-if-range)# switchport trunk native vlan 100
SW-1(config-if-range)# no shutdown
SW-1(config-if-range)# exit
SW-1(config)# end
SW-1# write memory
````



On **SW-2**:
````
SW-2(config)# interface range gigabitEthernet 0/1 - 2
SW-2(config-if-range)# switchport trunk native vlan 100
SW-2(config-if-range)# no shutdown
SW-2(config-if-range)# exit
SW-2(config)# end
SW-2# write memory
````





#### Verify Secure Trunk Configuration
On both switches:
````
show interfaces trunk
````
**Output;**
````
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      100
Gig0/2      on           802.1q         trunking      100
````

````
show interfaces gigabitEthernet 0/1 switchport
show interfaces gigabitEthernet 0/2 switchport
show vlan brief
````




----


### Step 2: Secure Unused Switchports

Unused switchports should be administratively disabled and assigned to an isolated VLAN called BlackHole.


#### hut down all unused switchports on SW-1.
First, identify the active interfaces.
````
SW-1# show interfaces status
SW-1# show vlan brief
````
<img width="715" height="707" alt="image" src="https://github.com/user-attachments/assets/303b73e8-bb4f-4598-b9fc-0cb0553ad390" />



##### There are 20 unused FastEthernet ports on SW-1.
````
SW-1# configure terminal
SW-1(config)# interface range fastEthernet 0/3 - 9 , fastEthernet 0/11 - 23
SW-1(config-if-range)# shutdown
SW-1(config-if-range)# exit
````



#### Create VLAN 999 and name it BlackHole.
````
SW-1(config)# vlan 999
SW-1(config-vlan)# name BlackHole
SW-1(config-vlan)# exit
````


The name must match ``BlackHole`` exactly.


#### Move all unused ports to the BlackHole VLAN.
````
SW-1(config)# interface range fastEthernet 0/3 - 9 , fastEthernet 0/11 - 23
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport access vlan 999
SW-1(config-if-range)# shutdown
SW-1(config-if-range)# exit
SW-1(config)# end
SW-1# write memory
````


**SW-1 Port Security Layout:**

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/1c306c52-d605-42b4-82cf-60f52e9e7718" />




Verify unused ports
````
SW-1# show vlan brief
SW-1# show interfaces status
````


-----



### Step 3: Implement Port Security

Port Security restricts the number of source MAC addresses that can communicate through a switchport.


#### Activate port security on all active access ports on SW-1

The active access ports are Fa0/1, Fa0/2, Fa0/10 and Fa0/24.

````
SW-1# configure terminal
SW-1(config)# interface range fastEthernet 0/1 - 2 , fastEthernet 0/10 , fastEthernet 0/24
SW-1(config-if-range)# switchport mode access
SW-1(config-if-range)# switchport port-security
````


#### Configure a maximum of four MAC addresses.
````
SW-1(config-if-range)# switchport port-security maximum 4
SW-1(config-if-range)# exit
````




#### Statically configure the MAC address of the PC connected to Fa0/1.
This is an important step because the assessment requires the actual MAC address of the connected PC.

##### 1. Find the MAC address.

Open the **PC** connected to **SW-1** ``Fa0/1``.


Navigate to:

**PC** → **Desktop** → **Command Prompt**:

````cmd
ipconfig /all
````

**Output:**
````
FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 0060.704E.E273
   Link-local IPv6 Address.........: FE80::260:70FF:FE4E:E273
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.99.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     192.168.99.1
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................: 
   DHCPv6 Client DUID..............: 00-01-00-01-10-E0-3C-D8-00-60-70-4E-E2-73
   DNS Servers.....................: ::
                                     0.0.0.0

Bluetooth Connection:

   Connection-specific DNS Suffix..: 
   Physical Address................: 00D0.58A2.4A4D
   Link-local IPv6 Address.........: ::
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
   DHCPv6 IAID.....................: 
   DHCPv6 Client DUID..............: 00-01-00-01-10-E0-3C-D8-00-60-70-4E-E2-73
   DNS Servers.....................: ::
                                     0.0.0.0
````


So in this I my MAC Address is:
````
0060.704E.E273
````


Then check:
````
SW-1# show port-security address
````
**Output:**
````
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
  10    0060.704E.E273    SecureConfigured              Fa0/1        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 1024
````



##### 2. Configure the static secure MAC address.
````
SW-1# configure terminal
SW-1(config)# interface fastEthernet 0/1
SW-1(config-if)# no switchport port-security mac-address 0060.704E.E273
SW-1(config-if)# switchport port-security mac-address 0010.11E8.3CBB
SW-1(config-if)# end
SW-1# write memory
````


> **Note**: `0060.704E.E273` is our MAC that we was checked.

#### Configure sticky MAC address learning.
````
SW-1(config)# interface range fastEthernet 0/1 - 2 , fastEthernet 0/10 , fastEthernet 0/24
SW-1(config-if-range)# switchport port-security mac-address sticky
````



#### Configure the Restrict violation mode.
````
SW-1(config-if-range)# switchport port-security violation restrict
SW-1(config-if-range)# exit
SW-1(config)# end
SW-1# write memory
````



-----



### Step 4: Configure DHCP Snooping

DHCP Snooping protects the network against unauthorized DHCP servers and helps limit DHCP starvation attacks.

A trusted port can receive DHCP server messages, while an untrusted port blocks unauthorized DHCP server messages when snooping is active for that VLAN.

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/9165a6b5-e48b-4230-8605-536889426162" />




#### Configure the trunk ports on SW-1 as trusted ports.
````
SW-1# configure terminal
SW-1(config)# interface range gigabitEthernet 0/1 - 2
SW-1(config-if-range)# ip dhcp snooping trust
SW-1(config-if-range)# exit
````



#### Limit untrusted ports on SW-1 to five DHCP packets per second.
All FastEthernet interfaces remain untrusted by default.
````
SW-1(config)# interface range fastEthernet 0/1 - 24
SW-1(config-if-range)# ip dhcp snooping limit rate 5
SW-1(config-if-range)# exit
SW-1(config)# end
SW-1# write memory
````


#### Enable DHCP Snooping globally and for VLANs 10, 20 and 99 on SW-2.
````
SW-2# configure terminal
SW-2(config)# ip dhcp snooping
SW-2(config)# ip dhcp snooping vlan 10,20,99
SW-2(config)# end
SW-2# write memory
````


----



### Step 5: Configure PortFast and BPDU Guard

PortFast allows access ports connected to end devices to enter the forwarding state immediately.

BPDU Guard protects the network by disabling a protected port when it receives an unexpected BPDU.



#### Enable PortFast on all active access ports on SW-1
````
SW-1# configure terminal
SW-1(config)# interface range fastEthernet 0/1 - 2 , fastEthernet 0/10 , fastEthernet 0/24
SW-1(config-if-range)# spanning-tree portfast
````


#### Enable BPDU Guard on all active access ports on SW-1
````
SW-1(config-if-range)# spanning-tree bpduguard enable
SW-1(config-if-range)# exit
SW-1(config)# end
SW-1# write memory
````





#### Configure global PortFast on SW-2
````
SW-2# configure terminal
SW-2(config)# spanning-tree portfast default
SW-2(config)# end
SW-2# write memory
````

> This command enables PortFast by default on nontrunking switchports.





#### Verify PortFast and BPDU Guard
**On SW-1:**
````
SW-1# show spanning-tree summary
SW-1# show spanning-tree interface fastEthernet 0/1 detail
SW-1# show running-config
````
**Output:**
````
Switch is in pvst mode
Root bridge for: BlackHole
Extended system ID           is enabled
Portfast Default             is disabled
PortFast BPDU Guard Default  is disabled
Portfast BPDU Filter Default is disabled
Loopguard Default            is disabled
EtherChannel misconfig guard is disabled
UplinkFast                   is disabled
BackboneFast                 is disabled
Configured Pathcost method used is short

Name                   Blocking Listening Learning Forwarding STP Active
---------------------- -------- --------- -------- ---------- ----------
VLAN0001                     1         0        0          2          3
VLAN0010                     1         0        0          3          4
VLAN0020                     1         0        0          2          3
VLAN0099                     1         0        0          2          3
VLAN0100                     1         0        0          1          2
VLAN0999                     0         0        0          2          2

---------------------- -------- --------- -------- ---------- ---------
````
**On SW-2:**
````
SW-2# show spanning-tree summary
SW-2# show running-config
````




Now we completed configuration.


----



#### Now we completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/31ca1675-c6ae-4c79-9c77-93e458cb1465" />



Now we got fulll score.


---------------------
