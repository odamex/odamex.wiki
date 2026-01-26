Port forwarding 10666 is pretty straightforward once you know where to click. Here’s the general playbook (works for most home routers):

* [1️⃣ Find the device you’re forwarding to](https://github.com/odamex/odamex/wiki/Port-Forward#1%EF%B8%8F%E2%83%A3-find-the-device-youre-forwarding-to)
* [2️⃣ Log into your router](https://github.com/odamex/odamex/wiki/Port-Forward#2%EF%B8%8F%E2%83%A3-log-into-your-router)
* [3️⃣ Find Port Forwarding
](https://github.com/odamex/odamex/wiki/Port-Forward#3%EF%B8%8F%E2%83%A3-find-port-forwarding)
* [4️⃣ Create the rule](https://github.com/odamex/odamex/wiki/Port-Forward#4%EF%B8%8F%E2%83%A3-create-the-rule)
* [5️⃣ Allow it through the device firewall](https://github.com/odamex/odamex/wiki/Port-Forward#5%EF%B8%8F%E2%83%A3-allow-it-through-the-device-firewall)
* [Static IP](https://github.com/odamex/odamex/wiki/Port-Forward#static-ip)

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
    link/ether **:**:**:**:**:** brd ff:ff:ff:ff:ff:ff
    inet 𝟭𝟗𝟮.𝟭𝟲𝟴.𝟭𝟬.𝟱/24 brd 192.168.10.255 scope global noprefixroute wlxd8ec5e9ee27c
       valid_lft forever preferred_lft forever
    inet6 ****::***:****:****:****/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```

## macOS:
1. Open the Terminal (you can quickly bring up the search bar called "Spotlight", and search for "terminal" with ⊞+Spacebar; you may also have to first open Finder and search for it).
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
        inet6 ****::***:****:****:****  prefixlen 64  scopeid 0x20<link>
        ether **:**:**:**:**:**  txqueuelen 1000  (Ethernet)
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

In our example, it's "Basic Setup>NAT>Virtual Servers". You can sometimes find it under names like:

* Advanced (instead of Basic)
* NAT
* Firewall
* Virtual Server
* Port Forwarding

# 4️⃣ Create the rule
<img width="804" height="611" alt="Port_Forward_v2_0" src="https://github.com/user-attachments/assets/18a41d0c-86c5-46be-ab2e-cda3bbbe08ca" />

Using our example router:

* You can optionally provide a service name. The depicted router has a list of popular games with default settings, but Odamex will not be listed.
* The IP address will be what we found in [Step 1](https://github.com/odamex/odamex/wiki/Port-Forward#1%EF%B8%8F%E2%83%A3-find-the-device-youre-forwarding-to). In this example, it's still **192.168.10.17**.
* If given the option, enable "NAT loopback".
* The Internal and External port numbers. By default, Odasrv starts on port 10666. You can actually start a server on any port, but 10666 is the default. If you intend to run multiple servers, you can have an arbitrary range of ports (that don't even have to start on 10666!). In our example, I'm running 10666-10669, which has room for four servers.
* Select the "UDP" protocol.
* Save/Apply the changes.
<img width="804" height="611" alt="Port_Forward_v2_1" src="https://github.com/user-attachments/assets/3cc2a94e-d69e-4cba-a9cd-4d71c5b06a20" />

# 5️⃣ Allow it through the device firewall

Make sure the machine itself isn’t blocking it:

Windows Firewall → Advanced Settings → Inbound Rules

Linux → ufw allow 10666

macOS → Firewall → Allow incoming connections

With this, 10666 should be unblocked and allow connections to Odasrv. Feel free to unblock 10667+ if you want to host more than one server.

# Static IP

> 💡 NOTE: This does **_not_** change your _public_ IP, what other devices and services online see, or make your public IP static. This only changes what IP address your device uses with your router on your local network!

If you're on Wi-Fi when running a server (Odasrv) on your own computer or device, it's helpful to set a Manual (Static) Local/LAN IP, as opposed to an Automatic (Dynamic) one managed by DHCP. We'll need six pieces of information:

### 1. IP address

This is just the local IP address from before. In our Windows example from earlier, it's **192.168.10.17**.

### 2. Subnetmask/Netmask

For the vast majority of home networks, this is 255.255.255.0.

### 3. Subnet prefix length

For the vast majority of home networks, this is 24.

### 4. Default Gateway

Again, this is the same from before. In our previous example, it was **192.168.10.1**.

### 5. DNS

This one might require some work. You'll need a Primary DNS, and optionally a secondary DNS. If neither you nor anyone else has set custom DNS servers, you can find what your ISP is using by default by doing the following:

#### Find your current DNS on Windows

1. Start `cmd`, then run `ipconfig /all`.
2. Check the output for the network device you're using ("Wireless LAN adapter Wi-Fi" in our example).
3. Look for the `DNS Servers`:
```
C:\Users\Odamex>ipconfig /all

Windows IP Configuration

   Host Name . . . . . . . . . . . . : DESKTOP-ODASRV
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : Home

Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : TP-Link Gigabit PCI Express Adapter
   Physical Address. . . . . . . . . : **-**-**-**-**-**
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : Home
   Description . . . . . . . . . . . : Intel(R) Dual Band Wireless-AC 7265
   Physical Address. . . . . . . . . : **-**-**-**-**-**
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::38ca:8eb5:2b87:8c42%21(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.10.17(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Sunday, January 25, 2026 10:32:50 AM
   Lease Expires . . . . . . . . . . : Monday, January 26, 2026 10:32:57 AM
   Default Gateway . . . . . . . . . : 192.168.10.1
   DHCP Server . . . . . . . . . . . : 192.168.10.1
   DHCPv6 IAID . . . . . . . . . . . : #########
   DHCPv6 Client DUID. . . . . . . . : **-**-**-**-**-**-**-**-**-**-**-**-**-**
   𝘿𝙉𝙎 𝙎𝙚𝙧𝙫𝙚𝙧𝙨 . . . . . . . . . . . : 𝟭𝟭.𝟮𝟮.𝟯𝟯.𝟰𝟰
                                       𝟱𝟱.𝟲𝟲.𝟳𝟳.𝟴𝟴
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

#### Find your current DNS on Linux

1. Open the Terminal and run `nmcli dev show`.
2. Check the output for the network device you're using ("Wireless LAN adapter Wi-Fi" in our example).
3. Look for the `DNS Servers`:

```
odamex@ud:~$ nmcli dev show
GENERAL.DEVICE:                         wlxd8ec5e9ee27c
GENERAL.TYPE:                           wifi
GENERAL.HWADDR:                         **:**:**:**:**:**
GENERAL.MTU:                            1500
GENERAL.STATE:                          100 (connected)
GENERAL.CONNECTION:                     Wireless LAN adapter Wi-Fi
GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnection/1
WIRED-PROPERTIES.CARRIER:               on
IP4.ADDRESS[1]:                         192.168.10.17/24
IP4.GATEWAY:                            192.168.10.1
IP4.ROUTE[1]:                           dst = 192.168.10.0/24, nh = 0.0.0.0, mt = 100
IP4.ROUTE[2]:                           dst = 0.0.0.0/0, nh = 192.168.10.1, mt = 100
IP4.ROUTE[3]:                           dst = 169.254.0.0/16, nh = 0.0.0.0, mt = 1000
𝙄𝙋𝟰.𝘿𝙉𝙎[𝟭]:                             𝟭𝟭.𝟮𝟮.𝟯𝟯.𝟰𝟰
𝙄𝙋𝟰.𝘿𝙉𝙎[𝟮]:                             𝟱𝟱.𝟲𝟲.𝟳𝟳.𝟴𝟴
IP4.DOMAIN[1]:                          Home
IP6.ADDRESS[1]:                         ****::****:****:****:****/64
IP6.GATEWAY:                            --
IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 1024
```

#### Find your current DNS on macOS

1. Open the Terminal and run `scutil --dns`.
2. Look for your `nameserver`:

```
ud:~ odamex$ scutil --dns
DNS configuration

resolver #1
  search domain[0] : Home
  𝙣𝙖𝙢𝙚𝙨𝙚𝙧𝙫𝙚𝙧[𝟬] : 𝟭𝟭.𝟮𝟮.𝟯𝟯.𝟰𝟰
  𝙣𝙖𝙢𝙚𝙨𝙚𝙧𝙫𝙚𝙧[𝟭] : 𝟱𝟱.𝟲𝟲.𝟳𝟳.𝟴𝟴
  if_index : 4 (en0)
  reach    : Reachable

resolver #2
  domain   : local
  options  : mdns
  timeout  : 5
  order    : 3000000

DNS configuration (for scoped queries)

resolver #1
  search domain[0] : Home
  𝙣𝙖𝙢𝙚𝙨𝙚𝙧𝙫𝙚𝙧[𝟬] : 𝟭𝟭.𝟮𝟮.𝟯𝟯.𝟰𝟰
  𝙣𝙖𝙢𝙚𝙨𝙚𝙧𝙫𝙚𝙧[𝟭] : 𝟱𝟱.𝟲𝟲.𝟳𝟳.𝟴𝟴
  if_index : 4 (en0)
  flags    : Scoped
  reach    : Reachable
```

#### Use a free DNS service

[Here is a list of free public DNS servers](https://heimdalsecurity.com/blog/best-free-public-dns-servers/), including:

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

#### Find a list of optimal DNS services

If you need more help finding your ISP's DNS servers, you want to find more options, pick the fastest DNS server, or don't trust these companies, you can use a neat tool (for Windows, Wine supposedly works) called [DNS Benchmark](https://www.grc.com/dns/benchmark.htm). V2 is a commercial product (and according to the developer a lot better), but [V1 is freeware](https://web.archive.org/web/20250801000000*/http://www.grc.com/files/DNSBench.exe).

### 6. MTU (optional)

This is optional, but some OSes do ask for it, and it can be an optimization step for your network.

To find this value on Windows, we can do the following ([tutorial here](https://www.sevenforums.com/tutorials/94721-mtu-limit-test-change-your-connections-mtu-limit.html)):

1. Start `cmd`/`Terminal`.
2. We need to ping google.com. Experiment with numbers of 1400-1500 to start with.
   * If Windows, run `ping google.com -f -l [number]`.
   * If Linux, run `ping4 -w 4 -s [number] google.com`.
   * If macOS, run `ping -c 4 -s [number] google.com`.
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

### Windows 8 and below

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

## Linux

Instructions vary wildly depending on both your distro and version. You'll need to search for instructions on setting up your distro's network settings for more details.

## macOS

1. Open the search bar or ⚙️ System Preferences and search for "🌐 Network".
2. Select your network on the left, and click "Advanced…" to find the changes you need to make.

## Reserving your static IP

After setting up your static IP address, it's strongly recommended to setup your router so that it doesn't unintentionally lease it to another device on your network, disconnecting your PC/device from the internet.

Like with port forwarding, the steps will vary wildly depending on router make and model. You'll need to lookup your router's instructions for specific details. The example router will be the same Comtrend device from before.

In our example, it's "Basic Setup>LAN".

<img width="804" height="1085" alt="Static_IP_4" src="https://github.com/user-attachments/assets/969bc16c-6603-4fb8-b168-c3cd847f6dfc" />

There are a few different ways to accomplish this task here.

* "Disable DHCP Server". This is the simplest approach, but has some drawbacks:
  * All devices on your network will need to have static IPs set. As soon as you turn this on, any devices with automatic IPs expecting to receive IPs via DHCP will be disconnected! If you live in a large household, you _**will**_ have people asking, 'Where's my wee fee!?'
  * Some cheaper consumer devices, e.g. small streaming sticks/boxes, do not allow users to manually configure IPs and DNS servers. If this is the case, you cannot disable DHCP and keep those devices connected at the same time.
* Keep the DHCP Server enabled, but restrict the addresses it can give out to a range your PC/device hosting a game server can't assign to. E.g., our example Windows device was given **192.168.10.17**, so if we set the range of IP addresses the router can give out from 192.168.10.[50-254], our game device's IP won't be leased out to another device on the network.
* Specifically tell the router to "Enable Automatic Static IP Reservation", and add your device's hardware MAC address (not to be confused with the Mac OS X) and static IP address (192.168.10.17). This will tell the router to reserve that IP only for that device.
  * The steps to finding your device's MAC address are similar to the ones for finding what DNS servers you're using.
    * Windows: `ipconfig /all`. Look for `Physical Address`.
    * Linus: `nmcli dev show`. Look for `GENERAL.HWADDR`.
    * macOS: `ifconfig`. Look for the 12-character hextet under your network device.