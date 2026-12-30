# Small Office Network - Cisco Packet Tracer

A complete small office LAN designed and configured in Cisco Packet Tracer.

## Topology
![Topology](topology.png)

- Router-Gateway (2911) - 192.168.1.1
- Switch-Core - 192.168.1.2 (VLAN1 management IP)
- File-Server - 192.168.1.10 (DHCP, DNS, HTTP)
- Network-Printer - 192.168.1.20
- PC-Finance-1, PC-Finance-2, PC-HR-1, PC-HR-2 - DHCP
- WiFi-AP - OfficeWiFi
- Laptop-Manager - Wireless, DHCP

## IP Addressing:
| Device | IP Address | Method |
|---|---|---|
| Router-Gateway | 192.168.1.1/24 | Static |
| Switch-Core | 192.168.1.2/24 | Static |
| File-Server | 192.168.1.10/24 | Static |
| Network-Printer | 192.168.1.20/24 | Static |
| 4 PCs (2 Finance + 2 HR) / Laptop | 192.168.1.100+ | DHCP |

## Services Configured:
- DHCP pool `serverPool`: Gateway 192.168.1.1, DNS 192.168.1.10, Start IP 192.168.1.100
- DNS: fileserver.local -> 192.168.1.10
- HTTP: Web server on File-Server, accessed via http://192.168.1.10
- Wi-Fi: SSID OfficeWiFi, WPA2-PSK

## Testing:

### DHCP Addressing
![DHCP](dhcp-addressing.png)

### Ping Test
![Ping Test](ping-tests.png)

![Ping Test2](ping-tests2.png)


### Web Server
![Web Server](Web-Server.png)

### Wi-Fi + DHCP
![WiFi](WiFi-dhcp.png)

### DNS Config
![DNS Config](dns-config.png)

### DNS Issue / Troubleshooting
![DNS Issue](dns-issue-troubleshooting.png)

- Ping Gateway 192.168.1.1 - Successful
- Ping Switch 192.168.1.2 - Successful
- Ping Server 192.168.1.10 - Successful
- Ping Printer 192.168.1.20 - Successful
- Web access via IP - Successful
- Wireless laptop DHCP + ping - Successful

## Encountered issue / Troubleshooting:
DNS record was configured and PCs received correct DNS via DHCP.
Ping by IP worked, ping by name intermittently failed in Packet Tracer.
I accessed services via IP and then Documented the issue as a simulator limitation.
Also encountered DHCP pool save issue and browser cache issue, resolved by
renewing DHCP and power-cycling PC.

## Future Improvements:
- VLANs for Finance / Management
- SSH on Router and Switch
- Inter-VLAN routing
