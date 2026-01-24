Port forwarding 10666 is pretty straightforward once you know where to click. Here’s the general playbook (works for most home routers):

# 1️⃣ Find the device you’re forwarding to

You’ll need the local/LAN IPv4 address of the computer/server running the service, _not_ your public one.

## Windows:
1. In your search bar (you can also bring this up with Ctrl+R), type `cmd`.
2. In the command prompt, type `ipconfig`.
3. Look for your local IPv4 IP address. Common ones include 192.168.0.#, 192.168.1.#, and 192.168.10.#.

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

## macOS/Linux:
ifconfig or ip a

👉 Tip: set this device to a static IP or DHCP reservation so it doesn’t change later.

# 2️⃣ Log into your router

Open a browser and go to the default gate you found, or try one of these common ones:

192.168.1.1

192.168.0.1

10.0.0.1

Log in with your router’s admin credentials.

# 3️⃣ Find Port Forwarding

Usually under:

Advanced

NAT

Firewall

Virtual Server

Port Forwarding

Routers love hiding this 😄

# 4️⃣ Create the rule

Fill it out like this:

Service Name: anything (e.g. 10666)

External Port / WAN Port: 10666

Internal Port / LAN Port: 10666

Internal IP: the device IP from step 1

Protocol:

Try TCP

Or UDP

Or Both (safe choice if unsure)

Save / Apply.

# 5️⃣ Allow it through the device firewall

Make sure the machine itself isn’t blocking it:

Windows Firewall → Advanced Settings → Inbound Rules

Linux → ufw allow 10666

macOS → Firewall → Allow incoming connections

With this, 10666 should be unblocked and allow connections to Odasrv. Feel free to unblock 10667+ if you want to host more than one server.