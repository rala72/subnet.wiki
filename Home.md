<!--# Subnet.jar-->
## **This library will probably soon be public**
Until then you can check it out and download on my [homepage](https://www.rala.io/#/library/subnet).


## Here is a snippet of my homepage about this library
### Used in
This library is used in following programms:
- [Subnettable (Desktop)](https://www.rala.io/#/programs/subnettable)
- [Subnettable (Android)](https://www.rala.io/#/apps/subnettable)

### Features & Examples
This library makes subnet-calculation easy. You just need an IP-address and a subnetmask and you can start!

Here are some examples for creating a subnet:

1. The easiest one: IP and Subnetmask<br>
≫`new Subnet("192.168.50.20", "255.255.255.0")`
can also be written with Prefix:<br>
≫`new Subnet("192.168.50.20", "/24")`

2. One elegant feature is, that you do not have to write ending .0!<br>
≫`new Subnet("10", "255")`

3. Another nice feature is, that you can combine binary and decimal in the subnetmask!<br>
≫`new Subnet("178.139", "255.255.11100000")`