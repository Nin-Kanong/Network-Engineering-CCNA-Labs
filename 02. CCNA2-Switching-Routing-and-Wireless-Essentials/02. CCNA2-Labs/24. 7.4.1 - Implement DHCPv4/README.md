<h1 align="center"> 7.4.1 - Implement DHCPv4 </h1>


---


### Lab Guide

[7.4.1 Packet Tracer - Implement DHCPv4.docx](https://github.com/user-attachments/files/35973898/7.4.1.Packet.Tracer.-.Implement.DHCPv4.docx)


---


### Objectives
- **Part 1**: Configure a Router as a DHCP Server
- **Part 2**: Configure DHCP Relay
- **Part 3**: Configure a Router as a DHCP Client

---


### Addressing Table

| Device     | Interface | IPv4 Address   | Subnet Mask     | Default Gateway |
| ---------- | --------- | -------------- | --------------- | --------------- |
| R1         | G0/0      | 192.168.10.1   | 255.255.255.0   | N/A             |
| R1         | S0/0/0    | 10.1.1.1       | 255.255.255.252 |                 |
| R2         | G0/0      | 192.168.20.1   | 255.255.255.0   | N/A             |
| R2         | G0/1      | DHCP Assigned  | DHCP Assigned   |                 |
| R2         | S0/0/0    | 10.1.1.2       | 255.255.255.252 |                 |
| R2         | S0/0/1    | 10.2.2.2       | 255.255.255.252 |                 |
| R3         | G0/0      | 192.168.30.1   | 255.255.255.0   | N/A             |
| R3         | S0/0/1    | 10.2.2.1       | 255.255.255.0   |                 |
| PC1        | NIC       | DHCP Assigned  | DHCP Assigned   | DHCP Assigned   |
| PC2        | NIC       | DHCP Assigned  | DHCP Assigned   | DHCP Assigned   |
| DNS Server | NIC       | 192.168.20.254 | 255.255.255.0   | 192.168.20.1    |

----


## Walkthrough

<img width="1231" height="611" alt="image" src="https://github.com/user-attachments/assets/0050f422-37fa-48fb-a05b-dfbcb6761d5f" />


----


### Part 1: Configure a Router as a DHCP Server


#### Step 1: Configure the excluded IPv4 addresses.

In this we will configure R2 to exclude the first 10 addresses from the R1 and R3 LANs.


**Access R2 configuration mode**:
````
R2> enable
R2# configure terminal
````

**Exclude the first 10 addresses from R1-LAN**:
````
R2(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
````

**Exclude the first 10 addresses from R3-LAN**:
````
R2(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.10
````



----

#### Step 2: Create a DHCP pool on R2 for the R1 LAN

**Create a DHCP pool named R1-LAN**:
````
R2(config)# ip dhcp pool R1-LAN
````

> The pool name must match ``R1-LAN`` exactly.



**Configure the network address, default gateway and DNS server**:
````
R2(dhcp-config)# network 192.168.10.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.10.1
R2(dhcp-config)# dns-server 192.168.20.254
R2(dhcp-config)# exit
````


**R1-LAN DHCP pool information**:

| Setting                 | Value            |
| ----------------------- | ---------------- |
| Pool name               | `R1-LAN`         |
| Network address         | `192.168.10.0`   |
| Subnet mask             | `255.255.255.0`  |
| Prefix length           | `/24`            |
| Default gateway         | `192.168.10.1`   |
| DNS Server              | `192.168.20.254` |
| First available address | `192.168.10.11`  |
| Last available address  | `192.168.10.254` |
| Available addresses     | 244              |


---



#### Step 3: Create a DHCP pool on R2 for the R3 LAN.

**Create a DHCP pool named R3-LAN**:
````
R2(config)# ip dhcp pool R3-LAN
````

**Configure the network address, default gateway and DNS server**:
````
R2(dhcp-config)# network 192.168.30.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.30.1
R2(dhcp-config)# dns-server 192.168.20.254
R2(dhcp-config)# exit
R2(config)# end
R2# write memory
````




**R3-LAN DHCP pool information:**

| Setting                 | Value            |
| ----------------------- | ---------------- |
| Pool name               | `R3-LAN`         |
| Network address         | `192.168.30.0`   |
| Subnet mask             | `255.255.255.0`  |
| Prefix length           | `/24`            |
| Default gateway         | `192.168.30.1`   |
| DNS Server              | `192.168.20.254` |
| First available address | `192.168.30.11`  |
| Last available address  | `192.168.30.254` |
| Available addresses     | 244              |



**Verify DHCP pools on R2**
````
R2# show ip dhcp pool
````
**Output:**
````
Pool R1-LAN :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.10.1         192.168.10.1     - 192.168.10.254    0    / 2     / 254

Pool R3-LAN :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.30.1         192.168.30.1     - 192.168.30.254    0    / 2     / 254
````



--------

### Part 2: Configure DHCP Relay

Because **R2** is located on a different network from PC1 and PC2, **R1** and **R3** must forward DHCP requests to **R2**.


<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/69ea911b-36aa-479b-86f9-694a529ff2f5" />



---


#### Step 1: Configure R1 and R3 as a DHCP relay agent


##### Configure DHCP Relay on R1

Open **R1**'s **CLI**:
````
R1> enable
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip helper-address 10.1.1.2
R1(config-if)# exit
R1(config)# end
R1# write memory
````


##### Configure DHCP Relay on R3
Open **R3**'s **CLI**:
````
R3> enable
R3# configure terminal
R3(config)# interface gigabitEthernet 0/0
R3(config-if)# ip helper-address 10.2.2.2
R3(config-if)# exit
R3(config)# end
R3# write memory
````


##### Verify the DHCP Relay configuration.
On R1:
````
R1# show ip interface gigabitEthernet 0/0
````
**Output:**
````
GigabitEthernet0/0 is up, line protocol is up (connected)
  Internet address is 192.168.10.1/24
  Broadcast address is 255.255.255.255
  Address determined by setup command
  MTU is 1500 bytes
  Helper address is 10.1.1.2
  Directed broadcast forwarding is disabled
  Outgoing access list is not set
  Inbound  access list is not set
  Proxy ARP is enabled
  Security level is default
  Split horizon is enabled
  ICMP redirects are always sent
  ICMP unreachables are always sent
  ICMP mask replies are never sent
  IP fast switching is disabled
  IP fast switching on the same interface is disabled
  IP Flow switching is disabled
  IP Fast switching turbo vector
  IP multicast fast switching is disabled
  IP multicast distributed fast switching is disabled
  Router Discovery is disabled
  IP output packet accounting is disabled
  IP access violation accounting is disabled
  TCP/IP header compression is disabled
  RTP/IP header compression is disabled
  Probe proxy name replies are disabled
  Policy routing is disabled
  Network address translation is disabled
  BGP Policy Mapping is disabled
  Input features: MCI Check
  WCCP Redirect outbound is disabled
  WCCP Redirect inbound is disabled
  WCCP Redirect exclude is disabled
````


On R3:
````
R3# show ip interface gigabitEthernet 0/0
````
**Output:**
````
GigabitEthernet0/0 is up, line protocol is up (connected)
  Internet address is 192.168.30.1/24
  Broadcast address is 255.255.255.255
  Address determined by setup command
  MTU is 1500 bytes
  Helper address is 10.2.2.2
  Directed broadcast forwarding is disabled
  Outgoing access list is not set
  Inbound  access list is not set
  Proxy ARP is enabled
  Security level is default
  Split horizon is enabled
  ICMP redirects are always sent
  ICMP unreachables are always sent
  ICMP mask replies are never sent
  IP fast switching is disabled
  IP fast switching on the same interface is disabled
  IP Flow switching is disabled
  IP Fast switching turbo vector
  IP multicast fast switching is disabled
  IP multicast distributed fast switching is disabled
  Router Discovery is disabled
  IP output packet accounting is disabled
  IP access violation accounting is disabled
  TCP/IP header compression is disabled
  RTP/IP header compression is disabled
  Probe proxy name replies are disabled
  Policy routing is disabled
  Network address translation is disabled
  BGP Policy Mapping is disabled
  Input features: MCI Check
  WCCP Redirect outbound is disabled
  WCCP Redirect inbound is disabled
  WCCP Redirect exclude is disabled
````



---


#### Step 2: Set PC1 and PC2 to receive IP addressing information from DHCP

##### Configure PC1 as a DHCP client
Go to **PC1** → **Desktop** → **IP Configuration** → **DHCP**:

<img width="972" height="661" alt="image" src="https://github.com/user-attachments/assets/7c055baf-fa64-4e3b-a42f-6dd3011cb72d" />


Now it this it will assign IP auto.

##### Configure PC2 as a DHCP client
Go to **PC2** → **Desktop** → **IP Configuration** → **DHCP**:

<img width="968" height="681" alt="image" src="https://github.com/user-attachments/assets/4b5a798c-dd15-43b4-ba73-d450f5ce1a0c" />




##### Verify DHCP bindings on R2
````
R2# show ip dhcp binding
````


---



### Part 3: Configure R2 as a DHCP Client

**R2** provides DHCP services to the internal networks while receiving its external IP address automatically from the ISP.

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/dba5dfca-1447-4224-9b0d-9aadfe79e5a8" />



#### Step 1: Configure the Gigabit Ethernet 0/1 interface on R2 to receive IP addressing from DHCP.
````
R2> enable
R2# configure terminal
R2(config)# interface gigabitEthernet 0/1
R2(config-if)# ip address dhcp
````

#### Step 2: Activate the interface.
````
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# end
R2# write memory
````


##### Verify the DHCP assigned IP address.
````
R2# show ip interface brief
````
**Output:**
````
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.20.1    YES manual up                    up 
GigabitEthernet0/1     unassigned      YES DHCP   up                    up 
Serial0/0/0            10.1.1.2        YES manual up                    up 
Serial0/0/1            10.2.2.2        YES manual up                    up 
Serial0/1/0            unassigned      YES unset  down                  down 
Serial0/1/1            unassigned      YES unset  down                  down 
Vlan1                  unassigned      YES unset  administratively down down
````


Now we completed the lab.


----------



#### NNow we completed the lab:

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/cb800abd-22dd-44cb-b27a-d3a2909ca936" />




Now we got full score.

--------



### Configuration Commands


#### R1 - DHCP Relay Agent
````
enable
configure terminal

interface gigabitEthernet 0/0
ip helper-address 10.1.1.2
exit

end
write memory
````


#### R2 - DHCP Server and DHCP Client

````
enable
configure terminal

service dhcp

ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10

ip dhcp pool R1-LAN
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.254
exit

ip dhcp pool R3-LAN
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.20.254
exit

interface gigabitEthernet 0/1
ip address dhcp
no shutdown
exit

end
write memory
````


#### R3 - DHCP Relay Agent
````
enable
configure terminal

interface gigabitEthernet 0/0
ip helper-address 10.2.2.2
exit

end
write memory
````



-----------------------------
