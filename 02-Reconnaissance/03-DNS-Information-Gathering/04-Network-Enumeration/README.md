# 04 - Network Enumeration

## 1. Objective
To understand network configuration, ARP tables, and routing information using Windows Command Prompt.

## 2. Tools Used
- Windows Command Prompt
- ipconfig
- arp
- route

## 3. Practical 1 - IP Configuration

Command:
ipconfig

Findings:
- Active interface: Wi-Fi
- IPv4 address: 10.242.99.x
- Subnet mask: 255.255.255.0
- Default gateway: 10.242.99.151

VirtualBox Host-Only Adapter:
- IPv4 address: 192.168.56.1
- Subnet mask: 255.255.255.0

## 4. Practical 2 - ARP Table

Command:
arp -a

Findings:
- Gateway IP was found in the ARP cache.
- Dynamic and static entries were observed.
- Multicast and broadcast addresses were identified.

## 5. Practical 3 - Routing Table

Command:
route print

Findings:
- Default route: 0.0.0.0
- Default gateway: 10.242.99.151
- Wi-Fi interface: 10.242.99.x
- VirtualBox network: 192.168.56.0/24

## 6. Conclusion

Successfully performed basic network enumeration using Windows commands.

Learned how to identify IP configuration, inspect ARP cache entries, and understand routing table information.

## 7. Authorization
All observations were collected from the local system and its network configuration.
