<h1 align="center"> 7.2.10 - Configure DHCPv4 </h1>



---


### Lab Guide

[7.2.10 Packet Tracer - Configure DHCPv4.docx](https://github.com/user-attachments/files/35971824/7.2.10.Packet.Tracer.-.Configure.DHCPv4.docx)


---


### Addressing Table

| Device     | Interface | IPv4 Address   | Subnet Mask     | Default Gateway |
| ---------- | --------- | -------------- | --------------- | --------------- |
| R1         | G0/0      | 192.168.10.1   | 255.255.255.0   | N/A             |
| R1         | S0/0/0    | 10.1.1.1       | 255.255.255.252 | N/A             |
| R2         | G0/0      | 192.168.20.1   | 255.255.255.0   | N/A             |
| R2         | G0/1      | DHCP Assigned  | DHCP Assigned   | N/A             |
| R2         | S0/0/0    | 10.1.1.2       | 255.255.255.252 | N/A             |
| R2         | S0/0/1    | 10.2.2.2       | 255.255.255.252 | N/A             |
| R3         | G0/0      | 192.168.30.1   | 255.255.255.0   | N/A             |
| R3         | S0/0/1    | 10.2.2.1       | 255.255.255.0   | N/A             |
| PC1        | NIC       | DHCP Assigned  | DHCP Assigned   | DHCP Assigned   |
| PC2        | NIC       | DHCP Assigned  | DHCP Assigned   | DHCP Assigned   |
| DNS Server | NIC       | 192.168.20.254 | 255.255.255.0   | 192.168.20.1    |




-----


### Objectives
- **Part 1**: Configure a Router as a DHCP Server
- **Part 2**: Configure DHCP Relay
- **Part 3**: Configure a Router as a DHCP Client
- **Part 4**: Verify DHCP and Connectivity


----


## Walkthrough

<img width="1237" height="668" alt="image" src="https://github.com/user-attachments/assets/7e7bd834-5755-4f38-b5a7-8f93b92f774b" />



---

### Part 1: Configure a Router as a DHCP Server

In this we will configure R2 as the centralized DHCP server for the R1 and R3 LANs.


#### Step 1: Configure the excluded IPv4 addresses.
Excluded addresses are reserved for devices that require static IP addresses, such as routers, servers and switch management interfaces.


##### Configure R2 to exclude the first 10 addresses from the R1 LAN
````
R2> enable
R2# configure terminal
R2(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
````


##### Configure R2 to exclude the first 10 addresses from the R3 LAN
````
R2(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.10
````




----



#### Step 2: Create a DHCP pool on R2 for the R1 LAN


##### Create a DHCP pool named R1-LAN
````
R2(config)# ip dhcp pool R1-LAN
````


##### Configure the network address, default gateway and DNS server
````
R2(dhcp-config)# network 192.168.10.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.10.1
R2(dhcp-config)# dns-server 192.168.20.254
R2(dhcp-config)# exit
````


| Setting         | Value            |
| --------------- | ---------------- |
| Pool name       | `R1-LAN`         |
| Network         | `192.168.10.0`   |
| Subnet mask     | `255.255.255.0`  |
| Default gateway | `192.168.10.1`   |
| DNS Server      | `192.168.20.254` |


----



#### Step 3: Create a DHCP pool on R2 for the R3 LAN

##### Create a DHCP pool named R3-LAN.
````
R2(config)# ip dhcp pool R3-LAN
````


##### Configure the network address, default gateway and DNS server
````
R2(dhcp-config)# network 192.168.30.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.30.1
R2(dhcp-config)# dns-server 192.168.20.254
R2(dhcp-config)# exit
R2(config)# end
R2# write memory
````

| Setting         | Value            |
| --------------- | ---------------- |
| Pool name       | `R3-LAN`         |
| Network         | `192.168.30.0`   |
| Subnet mask     | `255.255.255.0`  |
| Default gateway | `192.168.30.1`   |
| DNS Server      | `192.168.20.254` |


##### Verify DHCP pools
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

**Command explanation**:

| Command                    | Description                                 |
| -------------------------- | ------------------------------------------- |
| `ip dhcp excluded-address` | Reserves addresses that DHCP cannot assign. |
| `ip dhcp pool R1-LAN`      | Creates the R1 LAN DHCP pool.               |
| `ip dhcp pool R3-LAN`      | Creates the R3 LAN DHCP pool.               |
| `network`                  | Defines the DHCP subnet.                    |
| `default-router`           | Specifies the client's default gateway.     |
| `dns-server`               | Specifies the client's DNS server.          |
| `show ip dhcp pool`        | Displays DHCP pool information.             |



-------------



### Part 2: Configure DHCP Relay

DHCP clients initially send broadcast messages. Routers normally do not forward these broadcasts between different networks.


A DHCP Relay Agent forwards the client's DHCP request to a DHCP server on a different network using the ``ip helper-address`` command.

<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/147f4c87-26be-43ec-a6ed-01dd6a3adf33" />



#### Step 1: Configure R1 and R3 as a DHCP relay agent.


##### Configure the helper address for the LAN interface on R1.
````
R1> enable
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip helper-address 10.1.1.2
R1(config-if)# exit
R1(config)# end
R1# write memory
````

| Setting             | Value          |
| ------------------- | -------------- |
| DHCP Relay Agent    | R1             |
| LAN interface       | `G0/0`         |
| LAN IP address      | `192.168.10.1` |
| DHCP helper address | `10.1.1.2`     |
| DHCP Server         | R2             |


##### Verify DHCP Relay configuration.

On **R1** and **R3**:
````
show ip interface gigabitEthernet 0/0
````
**
**Output:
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




----


#### Step 2: Configure hosts to receive IP addressing information from DHCP

##### Configure PC1 as a DHCP client

Open **PC1** → **Desktop** → **IP Configuration** → **DHCP**:

<img width="967" height="667" alt="image" src="https://github.com/user-attachments/assets/5e989d69-3afd-424c-989d-17467390d480" />


Now we see auto IP.

##### Configure PC2 as a DHCP client.

Open **PC2** → **Desktop** → **IP Configuration** → **DHCP**:

<img width="972" height="658" alt="image" src="https://github.com/user-attachments/assets/a58191a2-bec4-4bff-b10a-056f0914df7c" />


Now we see auto IP.


##### the DHCP DORA process


<img width="1024" height="500" alt="download" src="https://github.com/user-attachments/assets/ea435cb8-01ad-4877-a021-0e7e27a5073a" />



--------


### Part 3: Configure a Router as a DHCP Client

**R2** acts as a DHCP server for the internal network, but its G0/1 interface must also act as a DHCP client to receive an IP address from the ISP.

<img width="1024" height="550" alt="download" src="https://github.com/user-attachments/assets/769e5edf-91c9-4d3d-9c23-1e94e82dea68" />


#### Configure R2 as a DHCP client

##### Configure G0/1 to receive an IP address automatically
````
R2> enable
R2# configure terminal
R2(config)# interface gigabitEthernet 0/1
R2(config-if)# ip address dhcp
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# end
R2# write memory
````

##### Verify that R2 received an IP address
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



-----



### Part 4: Verify DHCP and Connectivity


#### Step 1: Verify DHCP bindings

##### Verify the DHCP assigned addresses on R2
````
R2# show ip dhcp binding
````
**Output:**
````
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.11    0002.4AA5.1470           --                     Automatic
192.168.30.11    0004.9A97.2535           --                     Automatic
````


##### Verify DHCP pools
````
R2# show ip dhcp pool
````
**Output:**
````
Pool R1-LAN :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.10.1         192.168.10.1     - 192.168.10.254    1    / 2     / 254

Pool R3-LAN :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 2
 Pending event                  : none

 1 subnet is currently in the pool
 Current index        IP address range                    Leased/Excluded/Total
 192.168.30.1         192.168.30.1     - 192.168.30.254    1    / 2     / 254
````




##### Verify DHCP configuration
````
R2# show running-config
R2# show ip dhcp conflict
R2# show ip interface brief
R2# show ip route
````

-----


#### Step 2: Verify configurations.
##### Test PC1 connectivity.

On **PC1** → **Desktop** → **Command Prompt**:
````cmd
ipconfig /all
````

````cmd
ping 192.168.10.1
ping 10.1.1.2
ping 192.168.20.1
ping 192.168.20.254
ping 192.168.30.1
ping 192.168.30.11
````


##### Test PC2 connectivity.
````cmd
ipconfig /all
````

````cmd
ping 192.168.30.1
ping 10.2.2.2
ping 192.168.20.1
ping 192.168.20.254
ping 192.168.10.1
ping 192.168.10.11
````

Now we completed the Lab.

-----


#### Now we completed the Lab:


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/5461a5b3-202f-4efb-830e-4d4a2df7c810" />



Now we got full score.



-------------



### Summary Configuration Commands 

#### R1 - DHCP Relay Agent
````
enable
configure terminal
hostname R1
no ip domain-lookup

interface gigabitEthernet 0/0
description R1-LAN
ip address 192.168.10.1 255.255.255.0
ip helper-address 10.1.1.2
no shutdown
exit

interface serial 0/0/0
description WAN_TO_R2
ip address 10.1.1.1 255.255.255.252
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.1.1.2

line console 0
logging synchronous
exit

end
write memory
````


#### R2 - DHCP Server and DHCP Client

````
enable
configure terminal
hostname R2
no ip domain-lookup

service dhcp

interface gigabitEthernet 0/0
description DNS_SERVER_LAN
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
description CONNECTION_TO_ISP
ip address dhcp
no shutdown
exit

interface serial 0/0/0
description WAN_TO_R1
ip address 10.1.1.2 255.255.255.252
no shutdown
exit

interface serial 0/0/1
description WAN_TO_R3
ip address 10.2.2.2 255.255.255.252
no shutdown
exit

ip route 192.168.10.0 255.255.255.0 10.1.1.1
ip route 192.168.30.0 255.255.255.0 10.2.2.1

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

line console 0
logging synchronous
exit

end
write memory
````






#### R3 - DHCP Relay Agent
````
enable
configure terminal
hostname R3
no ip domain-lookup

interface gigabitEthernet 0/0
description R3-LAN
ip address 192.168.30.1 255.255.255.0
ip helper-address 10.2.2.2
no shutdown
exit

interface serial 0/0/1
description WAN_TO_R2
ip address 10.2.2.1 255.255.255.252
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 10.2.2.2

line console 0
logging synchronous
exit

end
write memory
````

-------



#### Configuration Commands for the Original PKA Activity Only

##### R1
````
enable
configure terminal
interface gigabitEthernet 0/0
ip helper-address 10.1.1.2
exit
end
write memory
````

##### R2
````
enable
configure terminal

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

##### R3
````
enable
configure terminal
interface gigabitEthernet 0/0
ip helper-address 10.2.2.2
exit
end
write memory
````



---------------
