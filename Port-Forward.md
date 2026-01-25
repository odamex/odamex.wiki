Port forwarding 10666 is pretty straightforward once you know where to click. Here’s the general playbook (works for most home routers):

# 1️⃣ Find the device you’re forwarding to

You’ll need the local/LAN IPv4 address of the computer/server running the service, _not_ your public one.

## Windows:
1. In your search bar (you can also bring this up with ⊞+R, or Command+R), type `cmd`.
2. In the command prompt, type `ipconfig`.
3. Look for your local IPv4 IP address. Common ones include 192.168.0.#, 192.168.1.#, and 192.168.10.#.
4. In our example below, it's **192.168.10.17**.

### Example

```
C:\Users\Odamex>ipconfig

Windows IP Configuration


Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Ethernet adapter Ethernet 2:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Ethernet adapter VirtualBox Host-Only Network:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::f563:3536:ab60:fed2%2
   IPv4 Address. . . . . . . . . . . : 192.168.56.1
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . :

Wireless LAN adapter Local Area Connection* 1:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Local Area Connection* 10:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::38ca:8eb5:2b87:8c42%21
   𝙄𝙋𝙫𝟰 𝘼𝙙𝙙𝙧𝙚𝙨𝙨. . . . . . . . . . . : 𝟭𝟗𝟮.𝟭𝟲𝟴.𝟭𝟬.𝟭𝟳
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.10.1

Ethernet adapter Bluetooth Network Connection:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

C:\Users\Odamex>
```

## Linix (Ubuntu depicted)
1. Open the terminal (sometimes a shortcut is ⊞+T or Command+T).
2. Run `ip a` or `ifconfig`. In our example below, it's **192.168.10.5**.

### Example (`ip a` depicted)
```
odamex@ud:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: wlxd8ec5e9ee27c: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether d8:ec:5e:9e:e2:7c brd ff:ff:ff:ff:ff:ff
    inet 𝟭𝟗𝟮.𝟭𝟲𝟴.𝟭𝟬.𝟱/24 brd 192.168.10.255 scope global noprefixroute wlxd8ec5e9ee27c
       valid_lft forever preferred_lft forever
    inet6 fe80::ba2:faae:7782:4343/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

## Mac OSX:
1. Open the Mac OSX Terminal (you may have to first open Finder and search for it).
2. Run `ifconfig`. In our example below, it's **192.168.10.5**.

### Example
~~~
ud:~ odamex$ ifconfig
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 621  bytes 49999 (49.9 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 621  bytes 49999 (49.9 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlxd8ec5e9ee27c: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 𝟭𝟗𝟮.𝟭𝟲𝟴.𝟭𝟬.𝟱  netmask 255.255.255.0  broadcast 192.168.10.255
        inet6 fe80::ba2:faae:7782:4343  prefixlen 64  scopeid 0x20<link>
        ether d8:ec:5e:9e:e2:7c  txqueuelen 1000  (Ethernet)
        RX packets 6023  bytes 1507314 (1.5 MB)
        RX errors 0  dropped 954  overruns 0  frame 0
        TX packets 2608  bytes 511535 (511.5 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
~~~

> 💡 Tip: Set your computer to a static IP or DHCP reservation so it doesn’t change later. For example, if you have DHCP enabled, your local IP might be 192.168.10.17 today, but 192.168.10.32 tomorrow, invalidating your port forwarding settings!

# 2️⃣ Log into your router

Open a browser and go to the Default Gateway. This will typically be your local IP address with the last number in the 4-number sequence changed to 1. E.g., in our above example with `192.168.10.17`, the Default Gateway is `192.168.10.1`. Some common ones include:

````
192.168.0.1
192.168.1.1
192.168.10.1
````

Log in with your router’s admin credentials.

# 3️⃣ Find Port Forwarding

The steps for finding this section of your router's settings will vary wildly between manufacturers (e.g., ARRIS, Cisco, NETGAR). A Comtrend router will be depicted below. If you have a different make, get your router's manual, or search online for online documentation of your specific make and model of router.

In my example, it's "Basic Setup>NAT>Virtual Servers". You can sometimes find it under names like:

* Advanced (instead of Basic)
* NAT
* Firewall
* Virtual Server
* Port Forwarding

<img width="804" height="611" alt="Port_Forward_0" src="https://github.com/user-attachments/assets/f8b03dfb-3ea6-406c-9f89-b5cd3a63d942" />

# 4️⃣ Create the rule
<img width="804" height="611" alt="Port_Forward_1" src="https://github.com/user-attachments/assets/722edfa9-1093-4a57-8098-fc7daa65a81b" />

Using my example router:

* You can optionally provide a service name. The depicted router has a list of popular games with default settings, but Odamex will not be listed.
* The IP address will be what we found in [Step 1](https://github.com/odamex/odamex/wiki/Port-Forward/_edit#1%EF%B8%8F%E2%83%A3-find-the-device-youre-forwarding-to). In this example, it's still **192.168.10.17**.
* If given the option, enable "NAT loopback".
* The Internal and External port numbers. By default, Odasrv starts on port 10666. You can actually start a server on any port, but 10666 is the default. If you intend to run multiple servers, you can have an arbitrary range of ports. In my example, I'm running 10671-10675, which has room for five servers, but 10666 is the default.
* Select the "UDP" protocol.
* Save/Apply the changes.
<img width="804" height="611" alt="Port_Forward_2" src="https://github.com/user-attachments/assets/42cb9207-8913-47c2-b016-c578ca74b964" />

# 5️⃣ Allow it through the device firewall

Make sure the machine itself isn’t blocking it:

Windows Firewall → Advanced Settings → Inbound Rules

Linux → ufw allow 10666

macOS → Firewall → Allow incoming connections

With this, 10666 should be unblocked and allow connections to Odasrv. Feel free to unblock 10667+ if you want to host more than one server.