Port forwarding 10666 is pretty straightforward once you know where to click. Here’s the general playbook (works for most home routers):

# 1️⃣ Find the device you’re forwarding to

You’ll need the local IP address of the computer/server running the service.

Windows:
In your search bar, type `cmd`
Type `ipconfig` → look for Default Gateway (usually 192.168.1.x)

macOS/Linux:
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