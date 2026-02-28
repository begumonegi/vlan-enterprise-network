# 🏢 VLAN-Based Enterprise Network Design  
Cisco Packet Tracer Project  

## 📌 Project Overview
This project simulates a small enterprise network using VLAN segmentation and Router-on-a-Stick architecture.

The goal was to design a structured, scalable network with inter-VLAN communication while applying core networking principles.

---

## 🏗 Network Topology
![Topology](topology.png)
- 1 × Cisco 1941 Router
- 1 × Cisco 2960 Switch
- 4 × End Devices (PCs)

Architecture:  
Switch ↔ Router (Trunk 802.1Q)  
Access ports assigned to VLANs  

---

## 🌐 VLAN Configuration

| VLAN | Name  | Network              |
|------|-------|----------------------|
| 10   | ADMIN | 192.168.10.0 /24     |
| 20   | IT    | 192.168.20.0 /24     |

---

## ⚙️ Implemented Features

- VLAN creation on Layer 2 switch
- Access port assignment
- Trunk port configuration (802.1Q encapsulation)
- Router subinterface configuration
- Router-on-a-Stick architecture
- Static IP addressing
- Default gateway configuration
- Successful inter-VLAN communication testing

---

## 🔁 Inter-VLAN Routing

Router subinterfaces:

- GigabitEthernet0/0.10 → 192.168.10.1
- GigabitEthernet0/0.20 → 192.168.20.1

Encapsulation:

encapsulation dot1Q 10
encapsulation dot1Q 20


---

## 🧪 Testing & Validation

- Ping tests within same VLAN → Successful
- Inter-VLAN ping tests → Successful
- First-packet ARP resolution observed (expected behavior)

---

## 🧠 Skills Applied

- VLAN segmentation
- IP subnetting
- 802.1Q trunking
- Inter-VLAN routing
- Cisco CLI configuration
- Network troubleshooting

---

## 🚀 Future Improvements

- Implement DHCP configuration
- Apply Access Control Lists (ACL)
- Simulate WAN / Internet connection
- Add additional departments (HR, Finance)
- Implement port security

---

## 👩‍💻 Author

Begum Onegi  
BSc Telecommunication Technologies & Data Transmission Engineering  
Riga Technical University (RTU)

Focused on network systems, data infrastructure, and intelligent communication technologies.
