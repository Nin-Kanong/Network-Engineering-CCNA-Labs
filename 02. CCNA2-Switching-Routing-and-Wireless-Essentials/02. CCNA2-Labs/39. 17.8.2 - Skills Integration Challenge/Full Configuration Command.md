<h1 align="center"> Full Configuration Commands </h1>


---



## Router R1

````
enable
configure terminal

service password-encryption
security passwords min-length 10
hostname R1
no ip domain-lookup
enable secret Ciscoenpa55

banner motd #Unauthorized access is prohibited!#

login block-for 180 attempts 4 within 120

ipv6 unicast-routing

ip domain-name CCNA-lab.com
username Admin1 privilege 15 secret Admin1pa55
crypto key generate rsa general-keys modulus 1024

line console 0
password Ciscoconpa55
login
exec-timeout 5 0
exit

line vty 0 4
login local
transport input ssh
exec-timeout 5 0
exit

interface gigabitEthernet 0/0
ip address 192.168.0.1 255.255.255.128
ipv6 address 2001:db8:acad::1/64
ipv6 address fe80::1 link-local
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.0.129 255.255.255.192
ipv6 address 2001:db8:acad:1::1/64
ipv6 address fe80::1 link-local
no shutdown
exit

interface gigabitEthernet 0/2
ip address 192.168.0.193 255.255.255.224
ipv6 address 2001:db8:acad:2::1/64
ipv6 address fe80::1 link-local
no shutdown
exit

interface serial 0/0/1
ip address 172.16.1.2 255.255.255.252
ipv6 address 2001:db8:2::1/64
ipv6 address fe80::1 link-local
no shutdown
exit

end
copy running-config startup-config
````

----



## Switch S1 - Staff

````
enable
configure terminal

service password-encryption
hostname S1
no ip domain-lookup
enable secret Ciscoenpa55

line console 0
password Ciscoconpa55
login
exec-timeout 5 0
exit

line vty 0 4
exec-timeout 5 0
exit

line vty 5 15
exec-timeout 5 0
exit

interface vlan 1
ip address 192.168.0.2 255.255.255.128
no shutdown
exit

ip default-gateway 192.168.0.1

end
copy running-config startup-config
````



---


## Switch S2 - Sales

````
enable
configure terminal

service password-encryption
hostname S2
no ip domain-lookup
enable secret Ciscoenpa55

line console 0
password Ciscoconpa55
login
exec-timeout 5 0
exit

line vty 0 4
exec-timeout 5 0
exit

line vty 5 15
exec-timeout 5 0
exit

interface vlan 1
ip address 192.168.0.130 255.255.255.192
no shutdown
exit

ip default-gateway 192.168.0.129

end
copy running-config startup-config
````


----


## Switch S3 - IT

````
enable
configure terminal

service password-encryption
hostname S3
no ip domain-lookup
enable secret Ciscoenpa55

line console 0
password Ciscoconpa55
login
exec-timeout 5 0
exit

line vty 0 4
exec-timeout 5 0
exit

line vty 5 15
exec-timeout 5 0
exit

interface vlan 1
ip address 192.168.0.194 255.255.255.224
no shutdown
exit

ip default-gateway 192.168.0.193

end
copy running-config startup-config
````






----------------
