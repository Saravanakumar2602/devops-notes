# 🌐 Networking Basics for DevOps

This section explains fundamental networking concepts required for DevOps, backend engineering, and system design.  
Networking helps different devices communicate over a network using protocols, IP addresses, and ports.

---

# 🌍 What is a Network?

A network is a group of devices connected together to share data.

Example:
- Laptop
- Mobile
- Server
- Router

These devices communicate using:
- IP Address → identifies device
- Port Number → identifies application
- Protocol → rules for communication

---

# 📡 Types of Networks

## LAN (Local Area Network)
LAN is a small network inside:
- Home
- Office
- College

Example:
WiFi network in your house

Features:
- High speed
- Small area
- Low latency

---

## MAN (Metropolitan Area Network)

MAN connects multiple LANs across a city.

Example:
City-wide internet provider

---

## WAN (Wide Area Network)

WAN connects networks across countries or globally.

Example:
Internet

Internet = LAN + MAN + WAN

---

# 🌐 IP Address

IP address is a unique number assigned to every device on a network.

Example:
```
192.168.1.1
```

This helps identify:
- Sender
- Receiver

Two types:

## Private IP (Local IP)

Used inside local network

Example:
```
192.168.x.x
10.x.x.x
172.16.x.x
```

These are not accessible from internet.

---

## Public IP (Global IP)

Assigned by ISP  
Used to communicate on internet

Example:
```
49.37.22.10
```

Router maps:
Private IP → Public IP using NAT

---

# 🔌 Port Numbers

IP address identifies device  
Port number identifies application

Example:

Browser → Port 80  
HTTPS → Port 443  
SSH → Port 22  

Total ports = 65535

Ranges:

0–1023 → System ports  
1024–49151 → Registered ports  
49152–65535 → Ephemeral ports  

---

# 📦 Protocols

Protocols define rules for communication.

## TCP (Transmission Control Protocol)

Features:
- Reliable
- Ordered
- Connection oriented
- Error checking

Example:
- File download
- Website loading

TCP ensures data reaches correctly.

---

## UDP (User Datagram Protocol)

Features:
- Fast
- No guarantee
- No order
- No retransmission

Example:
- Video call
- Gaming
- DNS

UDP is faster than TCP.

---

# 🌐 HTTP

HTTP is used for communication between:
Client → Server

Example:
Browser → Website

HTTP Methods:

GET → Fetch data  
POST → Create data  
PUT → Update data  
DELETE → Delete data  

---

# 📊 HTTP Status Codes

Server sends status codes.

### Success

200 → OK  
201 → Created  

### Client Error

400 → Bad request  
401 → Unauthorized  
403 → Forbidden  
404 → Not found  

### Server Error

500 → Server error  
503 → Service unavailable  

---

# 🌍 DNS

DNS converts domain name to IP address.

Example:

google.com → 142.250.183.14

Steps:

1 Client requests google.com  
2 DNS finds IP  
3 Server returns IP  
4 Browser connects  

DNS is like internet phonebook.

---

# 🧠 OSI Model

OSI model has 7 layers.

1 Physical  
2 Data Link  
3 Network  
4 Transport  
5 Session  
6 Presentation  
7 Application  

Each layer has responsibility.

---

# 🚚 Transport Layer

Transport layer handles:
- End to end communication
- Port numbers
- Reliability
- Flow control

Two protocols:

TCP  
UDP  

---

# 🔄 Multiplexing

Multiple apps send data:

Browser  
WhatsApp  
YouTube  

Transport layer combines all.

This is multiplexing.

---

# 🔄 Demultiplexing

Receiver receives data  
Uses port number  
Sends to correct app  

This is demultiplexing.

---

# 🤝 TCP 3 Way Handshake

TCP establishes connection.

Step 1  
Client → SYN  

Step 2  
Server → SYN ACK  

Step 3  
Client → ACK  

Connection established.

---

# 📡 Networking Devices

## Modem

Connects:
Home network → ISP

Converts:
Digital → Analog

---

## Router

Connects multiple networks.

Routes packets using IP.

---

## Switch

Connects devices in LAN.

Uses MAC address.

---

## Hub

Broadcasts data to all devices.

Old device.

---

## Bridge

Connects two networks.

Filters traffic.

---

# 🧭 Network Topologies

Bus  
Single cable

Ring  
Circular connection

Star  
Central hub

Mesh  
All connected

Tree  
Hierarchy

---

# 🔐 NAT

NAT maps:

Private IP → Public IP

Example:

192.168.1.2 → 49.37.22.10

Used in routers.

---

# 📡 DHCP

Automatically assigns:

IP address  
Gateway  
DNS  
Subnet mask  

Steps:

Discover  
Offer  
Request  
Acknowledge  

---

# 🌍 IPv4 vs IPv6

IPv4
32 bit
Limited addresses

Example:
192.168.1.1

IPv6
128 bit
Large address space

Example:
2001:db8::1

---

# 📬 Email Protocols

SMTP → send email  
POP3 → download email  
IMAP → sync email  

---

# 🌐 Client Server Model

Client requests data

Server responds

Example:
Browser → Website

---

# 🔄 Peer to Peer

Devices communicate directly

No server

Example:
Torrent

---

# 🧪 Networking Commands

Check connectivity
```
ping google.com
```

Show IP
```
ip a
```

Show ports
```
netstat -tulnp
```

DNS lookup
```
nslookup google.com
```

Trace route
```
traceroute google.com
```

HTTP request
```
curl google.com
```

---

# 📚 Learning Resource

Kunal Kushwaha Networking Videos

---

# 🚀 DevOps Journey

Linux Basics ✅  
Networking Basics ✅  
Shell Scripting  
Docker  
Kubernetes  
CI/CD