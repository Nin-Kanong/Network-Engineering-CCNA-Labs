<h1 align="center"> NetLab Company – Medium Office Network Design Project </h1>


---




## Configure the routers

### Configure NETLAB-ISP

Click on **NETLAB-ISP** -> **CLI**:

````
Router> enable
Router# configure terminal
Router(config)# hostname NETLAB-ISP
NETLAB-ISP(config)# no ip domain-lookup

NETLAB-ISP(config)# interface gigabitEthernet 0/0
NETLAB-ISP(config-if)# description TO_NETLAB_R1
NETLAB-ISP(config-if)# ip address 203.0.113.1 255.255.255.252
NETLAB-ISP(config-if)# no shutdown
NETLAB-ISP(config-if)# exit

NETLAB-ISP(config)# interface gigabitEthernet 0/1
NETLAB-ISP(config-if)# description TO_ISP_WEB01
NETLAB-ISP(config-if)# ip address 198.51.100.1 255.255.255.0
NETLAB-ISP(config-if)# no shutdown
NETLAB-ISP(config-if)# exit

NETLAB-ISP(config)# end
NETLAB-ISP# write memory
````




### Configure NETLAB-R1

**NETLAB-R1** is the company edge router.

It connects the core network to the simulated ISP.

````
Router> enable
Router# configure terminal
Router(config)# hostname NETLAB-R1
NETLAB-R1(config)# no ip domain-lookup

! Connection to the Layer 3 core switch
NETLAB-R1(config)# interface gigabitEthernet 0/0
NETLAB-R1(config-if)# description TO_SW_CORE
NETLAB-R1(config-if)# ip address 10.255.255.1 255.255.255.252
NETLAB-R1(config-if)# ip nat inside
NETLAB-R1(config-if)# no shutdown
NETLAB-R1(config-if)# exit

! Connection to the ISP
NETLAB-R1(config)# interface gigabitEthernet 0/1
NETLAB-R1(config-if)# description TO_NETLAB_ISP
NETLAB-R1(config-if)# ip address 203.0.113.2 255.255.255.252
NETLAB-R1(config-if)# ip nat outside
NETLAB-R1(config-if)# no shutdown
NETLAB-R1(config-if)# exit

! Route to internal company VLAN networks
NETLAB-R1(config)# ip route 10.10.10.0 255.255.255.0 10.255.255.2

! Default route toward ISP
NETLAB-R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1

! NAT address selection
NETLAB-R1(config)# access-list 1 permit 10.10.10.0 0.0.0.255

! NAT overload
NETLAB-R1(config)# ip nat inside source list 1 interface gigabitEthernet 0/1 overload

NETLAB-R1(config)# end
NETLAB-R1# write memory
````

---


## Configure the central multilayer switch

### Configure SW-CORE hostname

Click **SW-CORE** -> **CLI**:
````
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW-CORE
SW-CORE(config)# no ip domain-lookup
````


### Create all VLANs

````
SW-CORE(config)# vlan 10
SW-CORE(config-vlan)# name ADMIN_HR
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 20
SW-CORE(config-vlan)# name FINANCE
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 30
SW-CORE(config-vlan)# name SALES
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 40
SW-CORE(config-vlan)# name NETWORK_ENG
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 50
SW-CORE(config-vlan)# name TECH_SUPPORT
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 60
SW-CORE(config-vlan)# name SERVERS
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 70
SW-CORE(config-vlan)# name STAFF_WIFI
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 80
SW-CORE(config-vlan)# name GUEST_WIFI
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 90
SW-CORE(config-vlan)# name PRINTERS
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 99
SW-CORE(config-vlan)# name MANAGEMENT
SW-CORE(config-vlan)# exit

SW-CORE(config)# vlan 999
SW-CORE(config-vlan)# name NATIVE_UNUSED
SW-CORE(config-vlan)# exit
````



### Enable Layer 3 routing
````
SW-CORE(config)# ip routing
````


### Configure the routed link to NETLAB-R1

The physical connection is: `NETLAB-R1 G0/0 ↔ SW-CORE Fa0/24`.


````
SW-CORE(config)# interface fastEthernet 0/24
SW-CORE(config-if)# description ROUTED_LINK_TO_NETLAB_R1
SW-CORE(config-if)# no switchport
SW-CORE(config-if)# ip address 10.255.255.2 255.255.255.252
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````


The ``no switchport`` command changes the switchport into a routed Layer 3 port.



### Configure trunk to SW-FLOOR1
````
SW-CORE(config)# interface gigabitEthernet 0/1
SW-CORE(config-if)# description TRUNK_TO_SW_FLOOR1
SW-CORE(config-if)# switchport mode trunk
SW-CORE(config-if)# switchport trunk native vlan 999
SW-CORE(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,70,80,90,99,999
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````



### Configure trunk to SW-FLOOR2
````
SW-CORE(config)# interface gigabitEthernet 0/2
SW-CORE(config-if)# description TRUNK_TO_SW_FLOOR2
SW-CORE(config-if)# switchport mode trunk
SW-CORE(config-if)# switchport trunk native vlan 999
SW-CORE(config-if)# switchport trunk allowed vlan 10,20,30,40,50,60,70,80,90,99,999
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````


> The core has two independent uplinks, one to each floor.


### Configure server-room ports

**DHCP / DNS server**:
````
SW-CORE(config)# interface fastEthernet 0/1
SW-CORE(config-if)# description NETLAB_SRV01
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 60
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````

**Intranet / FTP server**:

````
SW-CORE(config)# interface fastEthernet 0/2
SW-CORE(config-if)# description NETLAB_SRV02
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 60
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````


**NAS**:
````
SW-CORE(config)# interface fastEthernet 0/3
SW-CORE(config-if)# description NETLAB_NAS01
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 60
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````

**Shared printer**:
````
SW-CORE(config)# interface fastEthernet 0/4
SW-CORE(config-if)# description NETLAB_PRINTER01
SW-CORE(config-if)# switchport mode access
SW-CORE(config-if)# switchport access vlan 90
SW-CORE(config-if)# spanning-tree portfast
SW-CORE(config-if)# no shutdown
SW-CORE(config-if)# exit
````




### Configure all VLAN gateway interfaces (SVIs)

Because ``SW-CORE`` is the multilayer switch, all department default gateways will be configured on it.








































