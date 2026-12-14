<h1 align="center"> Full Configuration Command </h1>


---


## Router:

````
enable
configure terminal
ipv6 unicast-routing

interface gigabitEthernet 0/0/0
ipv6 address 2001:DB8:ABCD:1::/64 eui-64
ipv6 address FE80::1 link-local
no shutdown
exit

interface gigabitEthernet 0/0/1
ipv6 address 2001:DB8:ABCD:2::/64 eui-64
ipv6 address FE80::2 link-local
no shutdown
exit

ipv6 dhcp pool STATELESS
dns-server 2001:DB8:ABCD:1::2
exit

interface gigabitEthernet 0/0/0
ipv6 nd other-config-flag
ipv6 dhcp server STATELESS
exit

ipv6 dhcp pool STATEFUL
address prefix 2001:DB8:ABCD:2::/64
dns-server 2001:DB8:ABCD:1::2
exit

interface gigabitEthernet 0/0/1
ipv6 nd managed-config-flag
ipv6 nd prefix 2001:DB8:ABCD:2::/64 no-autoconfig
ipv6 dhcp server STATEFUL
exit
end
copy running-config startup-config
````


-----
