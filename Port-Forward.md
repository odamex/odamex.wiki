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

You'll want to take the IPv4 Address from the network that will actually be hosting Odasrv. In this example, the intended network is "Wireless LAN adapter Wi-Fi". 

## Linux (Ubuntu depicted)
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
1. Open the Mac OSX Terminal (you can quickly bring up the search bar with ⊞+Spacebar; you may also have to first open Finder and search for it).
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

> 💡 NOTE: If you're using Wi-Fi, set your computer to a [Static IP](https://github.com/odamex/odamex/wiki/Port-Forward#static-ip) or DHCP reservation so it doesn’t change later. For example, if you have DHCP enabled, your local IP might be 192.168.10.17 today, but 192.168.10.32 tomorrow, invalidating your port forwarding settings!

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
* The IP address will be what we found in [Step 1](https://github.com/odamex/odamex/wiki/Port-Forward#1%EF%B8%8F%E2%83%A3-find-the-device-youre-forwarding-to). In this example, it's still **192.168.10.17**.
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

# Static IP

> 💡 NOTE: This does **_not_** change your _public_ IP, what other devices and services online see, or make your public IP static. This only changes what IP address your device uses with your router on your local network!

If you're on Wi-Fi when running a server (Odasrv) on your own computer or device, it's helpful to set a Manual (Static) Local/LAN IP, as opposed to an Automatic (Dynamic) one managed by DHCP. We'll need six pieces of information:

#### IP address

This is just the local IP address from before. In our Windows example from earlier, it's **192.168.10.17**.

#### Subnetmask/Netmask

For the vast majority of home networks, this is 255.255.255.0.

#### Subnet prefix length

For the vast majority of home networks, this is 24.

#### Default Gateway

Again, this is the same from before. In our previous example, it was **192.168.10.1**.

#### DNS

This one might require some work. You'll need a Primary DNS, and optionally a secondary DNS. [Here is a list of free public DNS servers](https://heimdalsecurity.com/blog/best-free-public-dns-servers/), including:

<table>
<tr>
<td><b>Service</b></td>
<td><b>Primary DNS</b></td>
<td><b>Secondary DNS</b></td>
</tr>
<tr>
<td>Google</td>
<td>8.8.8.8</td>
<td>8.8.4.4</td>
</tr>
<tr>
<td>Quad9</td>
<td>9.9.9.9</td>
<td>149.112.112.112</td>
</tr>
<tr>
<td>OpenDNS</td>
<td>208.67.222.222</td>
<td>208.67.220.220</td>
</tr>
<tr>
<td>Cloudflare</td>
<td>1.1.1.1</td>
<td>1.0.0.1</td>
</tr>
<tr>
<td>Alternate DNS</td>
<td>76.76.19.19</td>
<td>76.223.122.150</td>
</tr>
<tr>
<td>AdGuard DNS</td>
<td>94.140.14.14</td>
<td>94.140.15.15</td>
</tr>
<tr>
<td>DNS.WATCH</td>
<td>84.200.69.80</td>
<td>84.200.70.40</td>
</tr>
<tr>
<td>Comodo Secure DNS</td>
<td>8.26.56.26</td>
<td>8.20.247.20</td>
</tr>
<tr>
<td>CenturyLink</td>
<td>205.171.3.66</td>
<td>205.171.202.166</td>
</tr>
<tr>
<td>SafeDNS</td>
<td>195.46.39.39</td>
<td>195.46.39.40</td>
</tr>
<tr>
<td>CleanBrowsing</td>
<td>185.228.168.9</td>
<td>185.228.169.9</td>
</tr>
</table>

However, if you want to find more options, pick the fastest DNS server, don't trust these companies, or want to possibly find your own ISP's, you can use a neat tool (for Windows, Wine supposedly works) called [DNS Benchmark](https://www.grc.com/dns/benchmark.htm). V2 is a commercial product (and according to the developer a lot better), but [V1 is freeware](https://web.archive.org/web/20250801000000*/http://www.grc.com/files/DNSBench.exe).

#### MTU (optional)

This is optional, but some OSes do ask for it, and it can be an optimization step for your network.

To find this value on Windows, we can do the following ([tutorial here](https://www.sevenforums.com/tutorials/94721-mtu-limit-test-change-your-connections-mtu-limit.html)):

1. Start `cmd`/`Terminal`.
2. We need to ping google.com. Experiment with numbers of 1400-1500 to start with.
   * If Windows, run `ping google.com -f -l [number]`.
   * If Linux, run `ping4 -w 4 -s [number] google.com`.
   * If Mac OSX, run `ping -c 4 -s [number] google.com`.
3. A particular line should be printed four times in a row. If we get return diagnostics from `142.250.138.102`, increase the number. If it says `Packet needs to be fragmented but DF set.`, multiple occurrences of `timeout`, or a report of `100% packet loss`, decrease the number. We want the highest value for [number] that does not result in fragmentation.
4. Our intended MTU value is the highest value we got from before + 28. So if 1472 is the highest value that didn't cause fragmentation, our optimal MTU is 1500.

## Windows

### Windows 10 and above

On Windows 10, you can change the properties of individual network connections.

1. 🔎 search your PC for "Network status".
2. Go to 📶 Wi-Fi.
3. Click "Manage known networks".
4. Click the network you'll be using, then click "Properties".
5. Click the "Edit" button under "IP Settings".
6. Change "Automatic (DHCP)" to "Manual".
7. Turn IPv4 "On".
8. Fill out the five fields with the information you got earlier.
   * Optional: If you're on Windows, you can set your MTU by opening `cmd` as Administrator and performing the following:
   1. `netsh interface ipv4 show subinterfaces`
   2. `netsh interface ipv4 set subinterface "[your network under the Interface column]" mtu=[our final value] store=persistent`
   3. Restart your PC for change to take effect (optional, you don't need to do this immediately to start hosting!).

<img width="492" height="1423" alt="Static_IP_0" src="https://github.com/user-attachments/assets/7862a1bb-8a5b-42c2-81fa-0dd6b590de4b" />

### Windows 8

On Windows XP-8, we can only make these changes to all networks on a particular device (Ethernet, Wi-Fi, etc.).

1. Go to "Control Panel".
2. Search for "Network Connections" (and click "View network connections" if prompted).
3. Right-click the Wi-Fi device you'll be using, and click "⛨ Properties".
> <img width="377" height="474" alt="Static_IP_1" src="https://github.com/user-attachments/assets/ddcf8f26-c013-42a9-91f3-cbaaf9686cc8" />
4. Select "Internet Protocol Version 4 (TCP/IPv4)", and click "Properties".
> <img width="377" height="474" alt="Static_IP_2" src="https://github.com/user-attachments/assets/9a6a5d0c-f573-452d-bf00-552edc908c94" />
5. Fill in the fields using the information we got from earlier.
> <img width="414" height="461" alt="Static_IP_3" src="https://github.com/user-attachments/assets/0a4c569f-dc60-4dd3-900c-1dad40a3ba98" />

> 💡 Tip: These steps also work on Windows 10 and above if you want to enforce these across several networks.