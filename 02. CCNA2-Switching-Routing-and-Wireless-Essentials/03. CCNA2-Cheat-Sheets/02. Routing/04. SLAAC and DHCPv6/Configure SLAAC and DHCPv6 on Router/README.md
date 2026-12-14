<h1 align="center"> Configure SLAAC and DHCPv6 on Router </h1>



---



---


### Network Topology


<img width="1160" height="904" alt="image" src="https://github.com/user-attachments/assets/2d990db6-b273-4483-87fa-612cf6c24da3" />



---



| Category                   | Device         | Quantity | Purpose                 |
| -------------------------- | -------------- | -------- | ----------------------- |
| Network Devices → Routers  | Cisco ISR 4321 | 1        | IPv6 routing and DHCPv6 |
| Network Devices → Switches | 2960           | 2        | Connect PCs             |
| End Devices                | PC-PT          | 4        | Test IPv6 addressing    |


----



### **Connect all devices using cables**

Use these consistent device names throughout your Packet Tracer lab.

| No. | First Device     | Interface | Second Device    | Interface | Cable Type              |
| --- | ---------------- | --------- | ---------------- | --------- | ----------------------- |
| 1   | R1               | G0/0/0    | Switch-Stateless | G0/1      | Copper Cross-Over       |
| 2   | R1               | G0/0/1    | Switch-Stateful  | G0/1      | Copper Cross-Over       |
| 3   | Switch-Stateless | Fa0/1     | PC1              | Fa0       | Copper Straight-Through |
| 4   | Switch-Stateless | Fa0/2     | PC2              | Fa0       | Copper Straight-Through |
| 5   | Switch-Stateful  | Fa0/1     | PC3              | Fa0       | Copper Straight-Through |
| 6   | Switch-Stateful  | Fa0/2     | PC4              | Fa0       | Copper Straight-Through |

#### **Final device names**

| Original Name | New Device Name  |
| ------------- | ---------------- |
| Router0       | R1               |
| Switch0       | Switch-Stateless |
| Switch1       | Switch-Stateful  |
| PC0           | PC1              |
| PC1           | PC2              |
| PC2           | PC3              |
| PC3           | PC4              |

**Note:** The new names are consistent with your topology: PC1 and PC2 belong to the Stateless LAN; PC3 and PC4 belong to the Stateful LAN.




### Final Topology

<img width="1407" height="696" alt="image" src="https://github.com/user-attachments/assets/b6628449-a20d-4abd-92d9-0906dc823ef1" />




------



## Configure Router (R1)

Click **R1** -> Select the **CLI** tab -> Press **Enter**.


### Enable IPv6 routing
````
Router> enable
Router# configure terminal
Router(config)# ipv6 unicast-routing
````





### Configure the first interface (Stateless)

````
Router(config)# interface gigabitEthernet 0/0/0
Router(config-if)# ipv6 address 2001:DB8:ABCD:1::/64 eui-64
Router(config-if)# ipv6 address FE80::1 link-local
Router(config-if)# no shutdown
Router(config-if)# exit
````


### Configure the second interface (Stateful)
````
Router(config)# interface gigabitEthernet 0/0/1
Router(config-if)# ipv6 address 2001:DB8:ABCD:2::/64 eui-64
Router(config-if)# ipv6 address FE80::2 link-local
Router(config-if)# no shutdown
Router(config-if)# exit
````




then verify:
````
Router(config)# end
Router# show ipv6 interface brief
````


-----



## Configure Stateless DHCPv6

#### Create the Stateless DHCPv6 pool

````
Router(config)# ipv6 dhcp pool STATELESS
Router(config-dhcpv6)# dns-server 2001:DB8:ABCD:1::2
Router(config-dhcpv6)# exit
````




#### Apply Stateless DHCPv6 to G0/0/0
````
Router(config)# interface gigabitEthernet 0/0/0
Router(config-if)# ipv6 nd other-config-flag
Router(config-if)# ipv6 dhcp server STATELESS
Router(config-if)# exit
````






---


## Configure Stateful DHCPv6



#### Create the Stateful DHCPv6 pool

````
Router(config)# ipv6 dhcp pool STATEFUL
Router(config-dhcpv6)# address prefix 2001:DB8:ABCD:2::/64
Router(config-dhcpv6)# dns-server 2001:DB8:ABCD:1::2
Router(config-dhcpv6)# exit
````




#### Apply Stateful DHCPv6 to G0/0/1

````
Router(config)# interface gigabitEthernet 0/0/1
Router(config-if)# ipv6 nd managed-config-flag
Router(config-if)# ipv6 nd prefix 2001:DB8:ABCD:2::/64 no-autoconfig
Router(config-if)# ipv6 dhcp server STATEFUL
Router(config-if)# exit
````




---


### Save the router configuration
Enter:
````
Router(config)# end
Router# copy running-config startup-config
````



### Verify all configurations

Check router IPv6 addresses:
````
Router# show ipv6 interface brief
````

Check IPv6 routing table:
````
Router# show ipv6 route
````



#### Check DHCPv6 pools:
````
Router# show ipv6 dhcp pool
````


We should see both STATELESS and STATEFUL.

#### Check interfaces using DHCPv6:
````
Router# show ipv6 dhcp interface
````



#### Check DHCPv6 bindings:
````
Router# show ipv6 dhcp binding
````



------------





## Configure the four PCs


### Configure PC1
Click **PC1** -> Select **Desktop** -> Click **IP Configuration** -> Find IPv6 Configuration -> Select **Auto Config**:





































































