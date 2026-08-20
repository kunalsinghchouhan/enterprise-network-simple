# enterprise-network-sample
A Cisco Packet Tracer lab demonstrating IPv4 subnetting, static IP addressing, and inter-department routing using a router and switches.

# Enterprise Networking — Simple Router & Switch Lab

## Project Overview 

This project demonstrates the design and implementation of a small enterprise network using Cisco Packet Tracer.

The network consists of two departments:

- Accounts
- Delivery

Each department operates on its own subnet and communicates through a Cisco 2911 router.

The project involved subnetting a /24 network into two /25 networks, assigning static IP addresses, configuring router interfaces using Cisco IOS CLI, and verifying end-to-end communication between departments.

---

## Tools Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switches
- Cisco IOS CLI
- IPv4 Networking

---

## Technologies and Concepts

- IPv4 Subnetting
- Static IP Addressing
- Router Configuration
- Switch Configuration
- Connectivity Testing using Ping
- Network Documentation

---

## Network Topology
<img width="1032" height="488" alt="topology" src="https://github.com/user-attachments/assets/1cde6181-5d63-47ed-86db-5ea2b10f7205" />

---

## Network Design

### Accounts Department

Network Address:

192.168.40.0/25

Usable Host Range:

192.168.40.1 - 192.168.40.126

Default Gateway:

192.168.40.1

---

### Delivery Department

Network Address:

192.168.40.128/25

Usable Host Range:

192.168.40.129 - 192.168.40.254

Default Gateway:

192.168.40.129

---

## IP Address Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---------|-----------|-----------|------------|----------------|
| Router | G0/0 | 192.168.40.1 | 255.255.255.128 | N/A |
| Router | G0/1 | 192.168.40.129 | 255.255.255.128 | N/A |
| Accounts PC1 | NIC | 192.168.40.10 | 255.255.255.128 | 192.168.40.1 |
| Accounts PC2 | NIC | 192.168.40.11 | 255.255.255.128 | 192.168.40.1 |
| Delivery PC1 | NIC | 192.168.40.130 | 255.255.255.128 | 192.168.40.129 |
| Delivery PC2 | NIC | 192.168.40.131 | 255.255.255.128 | 192.168.40.129 |

---

## Router Configuration

```bash
enable
configure terminal

interface gigabitEthernet0/0
ip address 192.168.40.1 255.255.255.128
no shutdown
exit

interface gigabitEthernet0/1
ip address 192.168.40.129 255.255.255.128
no shutdown
exit

end
write
```

---

## Connectivity Verification

### Accounts → Delivery

PC0 successfully communicated with PC2 across different subnets.

<img width="578" height="508" alt="image" src="https://github.com/user-attachments/assets/451e0a15-2251-42e4-8c28-664cac3e7cc4" />


---

### Delivery → Accounts

PC2 successfully communicated with PC0 across different subnets.

<img width="597" height="510" alt="image" src="https://github.com/user-attachments/assets/5840ca49-530e-4e8a-adb1-810aa392105c" />


---

## Packet Flow Visualization

Packet Tracer simulation mode was used to observe ICMP packets traveling from the Accounts subnet to the Delivery subnet.

Packet path:

PC0 → Switch0 → Router → Switch1 → PC2

This verified that inter-subnet routing was functioning correctly.

<img width="1872" height="737" alt="image" src="https://github.com/user-attachments/assets/2308f9b6-f1ef-40d2-a9c6-bc31d617a8ba" />


---

## Router Interface Verification

Router interfaces were verified to be operational and configured with the correct IP addresses.

<img width="647" height="125" alt="image" src="https://github.com/user-attachments/assets/0a8555cd-632d-47de-bb88-57267284e66d" />


---
## Project Files

The Cisco Packet Tracer project file is included in this repository:

- `[enterprise-network-simple.zip](https://github.com/user-attachments/files/31254965/enterprise-network-simple.zip)'

You can download and open it using Cisco Packet Tracer.


## What I Learned

This project taught me how enterprise networks are segmented into multiple subnets and connected using routers.

I learned how to configure Cisco router interfaces, assign static IP addresses, and troubleshoot connectivity issues using ICMP and Packet Tracer simulation mode.

Understanding routing and subnetting is fundamental for careers in networking, cybersecurity, system administration, and cloud infrastructure.

---

## Skills Demonstrated

- Network Design
- IPv4 Subnetting
- Router and Switch Configuration
- Connectivity Testing using Ping
- Packet Flow Analysis
- Technical Documentation


---
These skills form the foundation of networking and cybersecurity roles such as SOC Analyst, Network Administrator, and Security Engineer.
