<h1 align="center"> Full Configuration Commands </h1>



---



## R1 - Full HSRP Configuration

````
enable
configure terminal

interface gigabitEthernet 0/1
standby version 2
standby 1 ip 192.168.1.254
standby 1 priority 150
standby 1 preempt
no shutdown
exit

end
write memory
````

---


## R3 - HSRP Configuration

````
enable
configure terminal

interface gigabitEthernet 0/0
standby version 2
standby 1 ip 192.168.1.254
no shutdown
exit

end
write memory
````

---


## S1 - Default Gateway Configuration

````
enable
configure terminal
ip default-gateway 192.168.1.254
end
write memory
````



----


## S3 - Default Gateway Configuration

````
enable
configure terminal
ip default-gateway 192.168.1.254
end
write memory
````


-----------------------
