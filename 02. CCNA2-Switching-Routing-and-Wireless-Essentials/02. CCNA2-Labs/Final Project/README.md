<h1 align="center"> NetLab Company – Medium Office Network Design Project </h1>


---




## Part 1: Configure the routers

We will configure the ISP first, then the company router.

The router between the multilayer switch and ISP will perform NAT, allowing all company VLANs to access the simulated external web server.

### Configure NETLAB-ISP

Click on **NETLAB-ISP** -> **CLI**:

````
Router> enable
Router# configure terminal
Router(config)# hostname NETLAB-ISP
NETLAB-ISP(config)# no ip domain-lookup
````

**WAN connection to company router:**
```
NETLAB-ISP(config)# interface gigabitEthernet 0/0
NETLAB-ISP(config-if)# description TO_NETLAB_R1
NETLAB-ISP(config-if)# ip address 203.0.113.1 255.255.255.252
NETLAB-ISP(config-if)# no shutdown
NETLAB-ISP(config-if)# exit
```


**External web server network:**
```
NETLAB-ISP(config)# interface gigabitEthernet 0/1
NETLAB-ISP(config-if)# description TO_ISP_WEB01
NETLAB-ISP(config-if)# ip address 198.51.100.1 255.255.255.0
NETLAB-ISP(config-if)# no shutdown
NETLAB-ISP(config-if)# exit
```

**Save:**
```
NETLAB-ISP(config)# end
NETLAB-ISP# write memory
````


**Our ISP router now has two networks:**
| Interface | Connected device | IP |
|---|---|---|
| G0/0 | NETLAB-R1 G0/1 | `203.0.113.1/30` |
| G0/1 | ISP-WEB01 Fa0 | `198.51.100.1/24` |

---


### Configure NETLAB-R1

**NETLAB-R1** is the company edge router.

It connects the core network to the simulated ISP.

Click **NETLAB-R1** → **CLI**.

````
Router> enable
Router# configure terminal
Router(config)# hostname NETLAB-R1
NETLAB-R1(config)# no ip domain-lookup
````


**Internal link to SW-CORE:**
```
NETLAB-R1(config)# interface gigabitEthernet 0/0
NETLAB-R1(config-if)# description TO_SW_CORE
NETLAB-R1(config-if)# ip address 10.255.255.1 255.255.255.252
NETLAB-R1(config-if)# ip nat inside
NETLAB-R1(config-if)# no shutdown
NETLAB-R1(config-if)# exit
```

**External link to NETLAB-ISP:**
```
NETLAB-R1(config)# interface gigabitEthernet 0/1
NETLAB-R1(config-if)# description TO_NETLAB_ISP
NETLAB-R1(config-if)# ip address 203.0.113.2 255.255.255.252
NETLAB-R1(config-if)# ip nat outside
NETLAB-R1(config-if)# no shutdown
NETLAB-R1(config-if)# exit
```


**Route back to internal company networks:**
```
NETLAB-R1(config)# ip route 10.10.10.0 255.255.255.0 10.255.255.2
```

**Default route to ISP:**
```
NETLAB-R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**NAT network selection**:
```
NETLAB-R1(config)# access-list 1 permit 10.10.10.0 0.0.0.255
```

**NAT overload:**
```
NETLAB-R1(config)# ip nat inside source list 1 interface gigabitEthernet 0/1 overload
NETLAB-R1(config)# end
NETLAB-R1# write memory
````







**What does this configuration do?**

| Feature | Function |
|---|---|
| G0/0 | Connects company router to core |
| G0/1 | Connects company router to ISP |
| NAT inside | Identifies internal company traffic |
| NAT outside | Identifies the ISP connection |
| Static route | Returns traffic to internal VLANs |
| Default route | Sends external traffic to ISP |
| NAT overload | Shares the WAN IP between company devices |


---


## Part 2: Configure SW-CORE (3560 Multilayer Switch)

In this it will connect both floors, provide the default gateways for all VLANs, route between departments, and connect the server room.


### 1. Set hostname
Click **SW-CORE** → **CLI**.

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-CORE
SW-CORE(config)# no ip domain-lookup
SW-CORE(config)# vtp mode transparent
```


### 2. Create all VLANs

**Create VLAN 10**
```cisco
SW-CORE(config)# vlan 10
SW-CORE(config-vlan)# name ADMIN_HR
SW-CORE(config-vlan)# exit
```

**Create VLAN 20**
```cisco
SW-CORE(config)# vlan 20
SW-CORE(config-vlan)# name FINANCE
SW-CORE(config-vlan)# exit
```

**Create VLAN 30**
```cisco
SW-CORE(config)# vlan 30
SW-CORE(config-vlan)# name SALES
SW-CORE(config-vlan)# exit
```

**Create VLAN 40**
```cisco
SW-CORE(config)# vlan 40
SW-CORE(config-vlan)# name NETWORK_ENG
SW-CORE(config-vlan)# exit
```

**Create VLAN 50**
```cisco
SW-CORE(config)# vlan 50
SW-CORE(config-vlan)# name TECH_SUPPORT
SW-CORE(config-vlan)# exit
```

**Create VLAN 60**
```cisco
SW-CORE(config)# vlan 60
SW-CORE(config-vlan)# name SERVERS
SW-CORE(config-vlan)# exit
```

**Create VLAN 70**
```cisco
SW-CORE(config)# vlan 70
SW-CORE(config-vlan)# name STAFF_WIFI
SW-CORE(config-vlan)# exit
```

**Create VLAN 80**
```cisco
SW-CORE(config)# vlan 80
SW-CORE(config-vlan)# name GUEST_WIFI
SW-CORE(config-vlan)# exit
```

**Create VLAN 90**
```cisco
SW-CORE(config)# vlan 90
SW-CORE(config-vlan)# name PRINTERS
SW-CORE(config-vlan)# exit
```

**Create VLAN 99**
```cisco
SW-CORE(config)# vlan 99
SW-CORE(config-vlan)# name MANAGEMENT
SW-CORE(config-vlan)# exit
```

**Create VLAN 999**
```cisco
SW-CORE(config)# vlan 999
SW-CORE(config-vlan)# name NATIVE_UNUSED
SW-CORE(config-vlan)# exit
```



**Verify:**
```
SW-CORE# show vlan brief
```


----


### 3. Enable Layer 3 routing**:
```
SW-CORE(config)# ip routing
```


> This enables the multilayer switch to route traffic between VLANs using its SVI interfaces.

---




### 4. Configure routed link to NETLAB-R1

Our cable connection is **NETLAB-R1** `G0/0` → **SW-CORE** `Fa0/24`.


Then configure:
```
SW-CORE(config)# interface fastEthernet 0/24
SW-CORE(config-if)# description ROUTED_LINK_TO_NETLAB_R1
SW-CORE(config-if)# no switchport
SW-CORE(config-if)# ip address 10.255.255.2 255.255.255.252
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


> This is a routed Layer 3 link, not a VLAN trunk.

---

### 5. Configure trunk links to both floors

First, configure the link to **SW-FLOOR1**:

```
SW-CORE(config)# interface gigabitEthernet 0/1
SW-CORE(config-if)# description TRUNK_TO_SW_FLOOR1
SW-CORE(config-if)# switchport trunk encapsulation dot1q
SW-CORE(config-if)# switchport mode trunk
SW-CORE(config-if)# switchport trunk native vlan 999
SW-CORE(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,70,80,90,99,999
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


Next, configure the link to **SW-FLOOR2**:
```
SW-CORE(config)# interface gigabitEthernet 0/2
SW-CORE(config-if)# description TRUNK_TO_SW_FLOOR2
SW-CORE(config-if)# switchport trunk encapsulation dot1q
SW-CORE(config-if)# switchport mode trunk
SW-CORE(config-if)# switchport trunk native vlan 999
SW-CORE(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,70,80,90,99,999
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```



----


### 6. Configure the three server ports


**NETLAB-SRV01**:
```cisco
SW-CORE(config)# interface fastEthernet 0/1
SW-CORE(config-if)# description NETLAB_SRV01_DHCP_DNS
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 60
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```

**NETLAB-SRV02:**
```cisco
SW-CORE(config)# interface fastEthernet 0/2
SW-CORE(config-if)# description NETLAB_SRV02_INTRANET_FTP
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 60
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


**NETLAB-NAS01:**
```cisco
SW-CORE(config)# interface fastEthernet 0/3
SW-CORE(config-if)# description NETLAB_NAS01_STORAGE
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 60
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


----


### 7. Configure the printer port

```
SW-CORE(config)# interface fastEthernet 0/4
SW-CORE(config-if)# description NETLAB_SHARED_PRINTER
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 90
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


---


### 8. Configure all ten SVI gateway interfaces

Our multilayer switch will provide the default gateway for each network.


**VLAN 10 - ADMIN_HR**:
```
SW-CORE(config)# interface vlan 10
SW-CORE(config-if)# description GATEWAY_ADMIN_HR
SW-CORE(config-if)# ip address 10.10.10.161 255.255.255.240
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```



**VLAN 20 - FINANCE**:
```
SW-CORE(config)# interface vlan 20
SW-CORE(config-if)# description GATEWAY_FINANCE
SW-CORE(config-if)# ip address 10.10.10.177 255.255.255.240
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


**VLAN 30 - SALES**:
```
SW-CORE(config)# interface vlan 30
SW-CORE(config-if)# description GATEWAY_SALES
SW-CORE(config-if)# ip address 10.10.10.65 255.255.255.224
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```



**VLAN 40 - NETWORK_ENG**:
```
SW-CORE(config)# interface vlan 40
SW-CORE(config-if)# description GATEWAY_NETWORK_ENG
SW-CORE(config-if)# ip address 10.10.10.1 255.255.255.224
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```



**VLAN 50 - TECH_SUPPORT**:
```
SW-CORE(config)# interface vlan 50
SW-CORE(config-if)# description GATEWAY_TECH_SUPPORT
SW-CORE(config-if)# ip address 10.10.10.33 255.255.255.224
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```



**VLAN 60 - SERVERS**:
```
SW-CORE(config)# interface vlan 60
SW-CORE(config-if)# description GATEWAY_SERVERS
SW-CORE(config-if)# ip address 10.10.10.193 255.255.255.240
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


**VLAN 70 - STAFF_WIFI**:
```
SW-CORE(config)# interface vlan 70
SW-CORE(config-if)# description GATEWAY_STAFF_WIFI
SW-CORE(config-if)# ip address 10.10.10.97 255.255.255.224
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


**VLAN 80 - GUEST_WIFI**:
```
SW-CORE(config)# interface vlan 80
SW-CORE(config-if)# description GATEWAY_GUEST_WIFI
SW-CORE(config-if)# ip address 10.10.10.129 255.255.255.224
SW-CORE(config-if)# ip helper-address 10.10.10.194
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```



**VLAN 90 - PRINTERS**:
```
SW-CORE(config)# interface vlan 90
SW-CORE(config-if)# description GATEWAY_PRINTERS
SW-CORE(config-if)# ip address 10.10.10.209 255.255.255.240
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```


**VLAN 99 - MANAGEMENT**:
```
SW-CORE(config)# interface vlan 99
SW-CORE(config-if)# description GATEWAY_MANAGEMENT
SW-CORE(config-if)# ip address 10.10.10.225 255.255.255.240
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
```

> VLAN999 is the native VLAN. It does not need an SVI or gateway.


---



### 9. Configure default routing

The core needs to send external traffic to NETLAB-R1:
```
SW-CORE(config)# ip route 0.0.0.0 0.0.0.0 10.255.255.1
```

---


### 10. Configure Spanning Tree

Make SW-CORE the root bridge for your office VLANs:

```
SW-CORE(config)# spanning-tree mode rapid-pvst

SW-CORE(config)# spanning-tree vlan 10,20,30,40,50,60,70,80,90,99 root primary
```


---


### Save configuration
```
SW-CORE(config)# end
SW-CORE# write memory
```

--------




## Part 3: Configure SW-FLOOR1

**SW-FLOOR1** connects the first-floor employee computers and wireless access points.


### 1. Configure hostname and VLANs

Click **SW-FLOOR1** → **CLI**.

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-FLOOR1
SW-FLOOR1(config)# no ip domain-lookup
SW-FLOOR1(config)# vtp mode transparent
```




### 2. Create VLANs individually


**Create VLAN 10 - ADMIN_HR**:
```
SW-FLOOR1(config)# vlan 10
SW-FLOOR1(config-vlan)# name ADMIN_HR
SW-FLOOR1(config-vlan)# exit
```

**Create VLAN 20 - FINANCE**:
```
SW-FLOOR1(config)# vlan 20
SW-FLOOR1(config-vlan)# name FINANCE
SW-FLOOR1(config-vlan)# exit
```

**Create VLAN 30 - SALES**:
```
SW-FLOOR1(config)# vlan 30
SW-FLOOR1(config-vlan)# name SALES
SW-FLOOR1(config-vlan)# exit
```

**Create VLAN 40 - NETWORK_ENG**:
```
SW-FLOOR1(config)# vlan 40
SW-FLOOR1(config-vlan)# name NETWORK_ENG
SW-FLOOR1(config-vlan)# exit
```

**Create VLAN 50 - TECH_SUPPORT**:
```
SW-FLOOR1(config)# vlan 50
SW-FLOOR1(config-vlan)# name TECH_SUPPORT
SW-FLOOR1(config-vlan)# exit
```

**Create VLAN 60 - SERVERS**:
```
SW-FLOOR1(config)# vlan 60
SW-FLOOR1(config-vlan)# name SERVERS
SW-FLOOR1(config-vlan)# exit
```


**Create VLAN 70 - STAFF_WIFI**:
```
SW-FLOOR1(config)# vlan 70
SW-FLOOR1(config-vlan)# name STAFF_WIFI
SW-FLOOR1(config-vlan)# exit
```


**Create VLAN 80 - GUEST_WIFI**:
```
SW-FLOOR1(config)# vlan 80
SW-FLOOR1(config-vlan)# name GUEST_WIFI
SW-FLOOR1(config-vlan)# exit
```


**Create VLAN 90 - PRINTERS**:
```
SW-FLOOR1(config)# vlan 90
SW-FLOOR1(config-vlan)# name PRINTERS
SW-FLOOR1(config-vlan)# exit
```


**Create VLAN 99 - MANAGEMENT**:
```
SW-FLOOR1(config)# vlan 99
SW-FLOOR1(config-vlan)# name MANAGEMENT
SW-FLOOR1(config-vlan)# exit
```


**Create VLAN 999 - NATIVE_UNUSED**:
```
SW-FLOOR1(config)# vlan 999
SW-FLOOR1(config-vlan)# name NATIVE_UNUSED
SW-FLOOR1(config-vlan)# exit
```



---



### 3. Configure Administration & HR

Ports `Fa0/1` and `Fa0/2`.
```
SW-FLOOR1(config)# interface range fastEthernet 0/1 - 2
SW-FLOOR1(config-if-range)# description ADMIN_HR_COMPUTERS
SW-FLOOR1(config-if-range)# switchport mode access
SW-FLOOR1(config-if-range)# switchport access vlan 10
SW-FLOOR1(config-if-range)# spanning-tree portfast
SW-FLOOR1(config-if-range)# no shutdown
SW-FLOOR1(config-if-range)# exit
```



### 4. Configure Finance














































