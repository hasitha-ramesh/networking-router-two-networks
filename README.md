# 🌐 Router-Based Network with Two Subnets (Cisco Packet Tracer)

## 📌 Project Overview

This project demonstrates how a router connects two different networks and enables communication between them.

---

## 🎯 Objective

* To design two separate networks
* To configure a router for inter-network communication
* To verify connectivity using ping

---

## 🛠️ Tools Used

* Cisco Packet Tracer

---

## 🧱 Network Design

* 2 PCs
* 2 Switches
* 1 Router

Topology:
PC1 ─ Switch ─ Router ─ Switch ─ PC2

---

## 🌐 IP Addressing

### Network 1

* PC1 → 192.168.1.2
* Router (G0/0) → 192.168.1.1

### Network 2

* PC2 → 192.168.2.2
* Router (G0/1) → 192.168.2.1

---

## ⚙️ Configuration

### Router Configuration

* Assigned IP addresses to interfaces
* Enabled interfaces using `no shutdown`

### PC Configuration

* Set IP address and default gateway

---

## 📡 Testing

* Ping from PC1 to PC2 successful

---

## 📸 Screenshots


### Network Topology
![Topology](images/topology.png)

### Router CLI config
![Router CLI Config](images/router-cli-config.png)

### Ping Success
![Ping](images/ping.png)


---

## 🚀 Key Concepts Learned

* Routing between networks
* Default gateway usage
* Router interface configuration
* Network troubleshooting

---

## 👨‍💻 Author

* Hasitha Ramesh
