<h1 align="center"> 11.1.10 - Implement Port Security </h1>



---



### Lab Guide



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





---


### Part 2: Verify Port Security


#### From PC1, ping PC2.

Open **PC1** → **Desktop** → **Command Prompt**:
````cmd
ping 10.10.10.11
````



> This traffic allows S1 to learn the MAC addresses of PC1 and PC2.



#### Verify that the MAC addresses were added to the running configuration.
On **S1**:
````
S1# show running-config | begin interface
````


#### Use port-security show commands to display configuration information.

##### Verify port security summary
````
S1# show port-security
````


##### Verify secure MAC addresses
````
S1# show port-security address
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


#### Important: Make sure both authorized MAC addresses have been learned before connecting the Rogue Laptop to Fa0/2.

We will use **FastEthernet0/3** for this test.

Select Copper Straight-Through and connect:
| Source       | Interface | Destination | Interface |
| ------------ | --------- | ----------- | --------- |
| Rogue Laptop | `Fa0`     | S1          | `Fa0/3`   |




##### On S1:
````
S1# show interfaces status
````



##### From Rogue Laptop:
````cmd
ping 10.10.10.10
ping 10.10.10.11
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


##### Test connectivity from Rogue Laptop
````cmd
ping 10.10.10.10
ping 10.10.10.11
````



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





- **Rogue Laptop connected**



Test connectivity from Rogue Laptop
````cmd
ping 10.10.10.10
````













