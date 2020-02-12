# Subnet Mask and Network Id
#### CIDR Notation : Classless inter domain routing

192.168.1.0/24<br>

1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 0 0 0 0 0 0 0 0<br>
 255.255.255.0 is subnet mask for CIDR /24<br>

Let check CIDR for those subnet mask

255. 255.248.0<br>

For 248 = 128+64+32+16+8  =>  1 1 1 1 1  0 0 0   ( 128  64  32  16  8 4  2  1 )<br>

255.255.248 => 8+8+5 = 21 bits CIDR 21<br>

Subnet Mask = 255.255.248.0/21<br>

#### Example  1
**IP address: 192.168.40.55/21 — What is Network ID?**<br>

 - 3 digit here is 40 => 0 0 1 0 1 0 0<br>
 - 3rd Octed mask =>  1  1  1 1 1 0 0 0
Here network Id is 192.168.40.0/21  ( 255.255.248.0 - Subnet Mask)

#### Example 2
**IP address : 192.168.45.55/21 — What is network Id ?**<br>
 - 3rd Digit here is 45 => 	 1 0 1
 - 3rd Octed mask =>      1 1 1 1 1 1 0 0 0  ( /21 -> 1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 1 1 1 1 1 0 0 0 . 0 0 0 0 0 0 0 0 )

- Network Id => 192.168.40.0/21

#### Example 3
  - Mask : 255.255.255.192 => /26 ( 1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 1 1 0 0 0 0 0 0)
  - **IP Adress  : 192.168.45.55 , What is network Id  ?**

 - 4th Octed digit 55 => 0 0 1 1  0 1 1 1 
 - 4th Octed mask     => 1 1  0 0 0 0 0 0 => 192.168.45.0/26

How many IP addresses in network Id /26 =>   1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 1 1 1 1 1 1 1 1 . 1 1 0 0 0 0 0 0 ( Count zeros  backwards 1+2+4+8+16+32 = 62 addresses 

