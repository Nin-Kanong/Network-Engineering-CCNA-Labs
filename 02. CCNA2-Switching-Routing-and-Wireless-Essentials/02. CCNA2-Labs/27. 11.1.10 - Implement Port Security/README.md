<h1 align="center"> 11.1.10 - Implement Port Security </h1>



---



### Lab Guide

[11.1.10 Packet Tracer - Implement Port Security.docx](https://github.com/user-attachments/files/36177134/11.1.10.Packet.Tracer.-.Implement.Port.Security.docx)


---


### Addressing Table

| Device       | Interface | IP Address    | Subnet Mask     |
| ------------ | --------- | ------------- | --------------- |
| S1           | `VLAN 1`  | `10.10.10.2`  | `255.255.255.0` |
| PC1          | NIC       | `10.10.10.10` | `255.255.255.0` |
| PC2          | NIC       | `10.10.10.11` | `255.255.255.0` |
| Rogue Laptop | NIC       | `10.10.10.12` | `255.255.255.0` |



---


### Objective
- **Part 1**: Configure Port Security

- **Part 2**: Verify Port Security

----




## Walkthrough

<img width="1083" height="592" alt="image" src="https://github.com/user-attachments/assets/77b02db9-fc96-475e-a54d-be81badd95bb" />



----


### Part 1: Configure Port Security

#### Enable port security on FastEthernet0/1 and FastEthernet0/2.
Open **S1** → **CLI**
````
S1> enable
S1# configure terminal
````
````
S1(config)# interface range fastEthernet 0/1 - 2
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport port-security
````


#### Set the maximum number of devices to one per port.
````
S1(config-if-range)# switchport port-security maximum 1
````


This configuration allows only one secure source MAC address on each interface.

| Interface | Maximum Secure MAC Addresses |
| --------- | ---------------------------- |
| `Fa0/1`   | 1                            |
| `Fa0/2`   | 1                            |




#### Configure sticky MAC address learning.
````
S1(config-if-range)# switchport port-security mac-address sticky
````





#### Configure Restrict violation mode.
````
S1(config-if-range)# switchport port-security violation restrict
S1(config-if-range)# no shutdown
S1(config-if-range)# exit
````


Restrict mode performs the following actions when an unauthorized source MAC address is detected:
- Drops unauthorized traffic.
- Increments the security violation counter.
- Generates a security notification.
- Keeps the switch port operational.



#### Disable all remaining unused ports.
````
S1(config)# interface range fastEthernet 0/3 - 24, gigabitEthernet 0/1 - 2
S1(config-if-range)# shutdown
S1(config-if-range)# exit
````
````
S1(config)# end
S1# write memory
````

> This prevents unauthorized devices from connecting to unused physical interfaces.



**Verify interface status**
````
S1# show interfaces status
````

<img width="688" height="447" alt="image" src="https://github.com/user-attachments/assets/e6f717e3-edda-4256-b41c-f02336441908" />




---


### Part 2: Verify Port Security


#### From PC1, ping PC2.

Open **PC1** → **Desktop** → **Command Prompt**:
````cmd
ping 10.10.10.11
````
**Output:**
````
Pinging 10.10.10.11 with 32 bytes of data:

Reply from 10.10.10.11: bytes=32 time=1ms TTL=128
Reply from 10.10.10.11: bytes=32 time<1ms TTL=128
Reply from 10.10.10.11: bytes=32 time<1ms TTL=128
Reply from 10.10.10.11: bytes=32 time<1ms TTL=128

Ping statistics for 10.10.10.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms
````

> This traffic allows S1 to learn the MAC addresses of PC1 and PC2.



#### Verify that the MAC addresses were added to the running configuration.
On **S1**:
````
S1# show running-config | begin interface
````
**Output:**
````
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky 
 switchport port-security violation restrict 
 switchport port-security mac-address sticky 00E0.B027.2245
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky 
 switchport port-security violation restrict 
 switchport port-security mac-address sticky 0001.647C.697E
!
````


#### Use port-security show commands to display configuration information.

##### Verify port security summary
````
S1# show port-security
````
**Output:**
````
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
        Fa0/1        1          1                 0         Restrict
        Fa0/2        1          1                 0         Restrict
----------------------------------------------------------------------
````



##### Verify secure MAC addresses
````
S1# show port-security address
````
**Output:**
````
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
   1    00E0.B027.2245    SecureSticky                  Fa0/1        -
   1    0001.647C.697E    SecureSticky                  Fa0/2        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 1024
````



##### Verify individual interfaces
````
S1# show port-security interface fastEthernet 0/1
S1# show port-security interface fastEthernet 0/2
````



Then save it:
````
S1# write memory
````


> **Important**: Make sure both authorized MAC addresses have been learned before connecting the Rogue Laptop to ``Fa0/2``.


Now in this we completed to configure the lab.




#### Important: Make sure both authorized MAC addresses have been learned before connecting the Rogue Laptop to Fa0/2.

We will use **FastEthernet0/3** for this test.

Select Copper Straight-Through and connect:
| Source       | Interface | Destination | Interface |
| ------------ | --------- | ----------- | --------- |
| Rogue Laptop | `Fa0`     | S1          | `Fa0/3`   |

<img width="1042" height="657" alt="image" src="https://github.com/user-attachments/assets/4ec9295b-6d22-42c7-ae21-66fe1e60178f" />



##### On S1:
````
S1# show interfaces status
````

<img width="692" height="426" alt="image" src="https://github.com/user-attachments/assets/a52f6a96-f2b6-46a3-b0e2-143f09d6eb5f" />


Now we see:
````
Fa0/3                        disabled 1          auto    auto  10/100BaseTX
````



##### From Rogue Laptop:
````cmd
ping 10.10.10.10
````
**Output:**
````
Pinging 10.10.10.10 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 10.10.10.10:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
````


````cmd
ping 10.10.10.11
````
**Output:**
````
Pinging 10.10.10.11 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 10.10.10.11:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
````




#### Enable the port and verify Rogue Laptop connectivity.
##### Enable FastEthernet0/3
````
S1# configure terminal
S1(config)# interface fastEthernet 0/3
S1(config-if)# switchport mode access
S1(config-if)# no shutdown
S1(config-if)# end
````


After finished config it will show this:

<img width="995" height="592" alt="image" src="https://github.com/user-attachments/assets/908dc90f-e82a-437c-939b-10f74cbf8cda" />




##### Test connectivity from Rogue Laptop
````cmd
ping 10.10.10.10
ping 10.10.10.11
````
<img width="520" height="413" alt="image" src="https://github.com/user-attachments/assets/c12b0b84-53ac-45ce-a60e-82d79f1d19b4" />



> This happens because Fa0/3 does not have port security configured.




##### Shut down FastEthernet0/3 again
````
S1# configure terminal
S1(config)# interface fastEthernet 0/3
S1(config-if)# shutdown
S1(config-if)# end
````

**Verify**
````
S1# show interfaces status
````
<img width="710" height="430" alt="image" src="https://github.com/user-attachments/assets/28f2093c-da8d-48e3-b3a7-1ea8c0857b2d" />


> ``Fa0/3`` should show disabled again.





#### Disconnect PC2 and connect Rogue Laptop to FastEthernet0/2.

Use the **Delete** tool in Packet Tracer to remove the **Ethernet cable** connecting PC2 to S1.

Also remove the connection between Rogue Laptop and ``Fa0/3``.

Connect the Rogue Laptop to the secured port:

| Source       | Interface | Destination | Interface |
| ------------ | --------- | ----------- | --------- |
| Rogue Laptop | `Fa0`     | S1          | `Fa0/2`   |


> **what happens:**

- **PC2 connected**:

<img width="208" height="150" alt="download" src="https://github.com/user-attachments/assets/73c8b6d5-5c44-4656-a4e2-829650b68f16" />


- **Rogue Laptop connected**:

<img width="208" height="150" alt="download" src="https://github.com/user-attachments/assets/b0bd044f-e66b-49ea-b30c-ee7ba9ac3255" />




Test connectivity from Rogue Laptop
````cmd
ping 10.10.10.10
````





#### Display the port security violations.
On **S1**:
````
S1# show port-security interface fastEthernet 0/2
````



#### **Disconnect Rogue Laptop and Reconnect PC2**

**Delete** the cable connecting the Rogue Laptop to `Fa0/2`.

Reconnect the original PC2 using a **Copper Straight-Through** cable.

| Source | Interface | Destination | Interface |
| ------ | --------- | ----------- | --------- |
| PC2    | `Fa0`     | S1          | `Fa0/2`   |


Test connectivity from PC2
````cmd
ping 10.10.10.10
````



Now we completed the Lab.

-----



#### Now we completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/3c5974ec-1586-4770-ab35-bb0432234b2b" />




Now we got full score.


--------------------------


