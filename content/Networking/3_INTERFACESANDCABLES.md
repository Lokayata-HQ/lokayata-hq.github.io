---
title: Interfaces and Cabes
tags:
  - networking
  - ethernet
  - cabling
  - hardware
aliases:
  - Ethernet and Network cabling
  - Physical layer cabling
---
---
tags:
  - networking
  - ethernet
  - cabling
  - hardware
aliases:
  - Ethernet and Network Cabling
  - Physical Layer Cabling
---

# Connecting Devices in a Network (Cabling & Ethernet)

## Switch Ports & RJ45
* **Interfaces (Ports):** On the front of a network switch, the physical connection slots are known as **interfaces**. For example, a 24-port switch provides 24 Ethernet interfaces.
* **RJ45 (Registered Jack 45):** The standard physical port shape used for **wired** Ethernet connections.
* **Ethernet Cables:** Cables terminated with **RJ45 connectors** plug into RJ45 ports to physically connect end devices (like PCs) to the network.

---

## Ethernet Overview
* **Definition:** Ethernet is a collection of networking protocols and standards (defined under **IEEE 802.3** in **1983**).
* **IEEE:** *Institute of Electrical and Electronics Engineers*.

> [!question] Why do we need protocols and standards?
> Network protocols provide a **common language** so different systems can communicate reliably. Ethernet standards also define the specific types of physical cabling and signaling required.

---

## Bits, Bytes & Network Speed
Network connection speeds are measured in **bits per second (bps)** rather than bytes per second because data is transmitted across a network sequentially bit-by-bit (whereas storage on a hard drive is measured in bytes).

* **Bit:** A binary value representing either `0` or `1` (the fundamental language computers operate in).
* **Byte:** A series of **8 bits** (`1 Byte = 8 bits`).

### Data Rate Units
| Unit | Bit Equivalent |
| :--- | :--- |
| **1 Kilobit (Kb)** | $1,000\text{ bits}$ ($10^3$) |
| **1 Megabit (Mb)** | $1,000,000\text{ bits}$ ($10^6$) |
| **1 Gigabit (Gb)** | $1,000,000,000\text{ bits}$ ($10^9$) |
| **1 Terabit (Tb)** | $1,000,000,000,000\text{ bits}$ ($10^{12}$) |

![[converts.png]]

---

## Copper Cabling & Ethernet Standards

![[ethstandards.png|1070]]

### Naming Convention Breakdown
* **`B` (BASE):** Baseband signaling.
* **`T`:** Twisted Pair copper cabling.

### UTP (Unshielded Twisted Pair) Cables
* **Unshielded:** The internal copper wires have no metallic shielding around them.
* **Vulnerability:** Because they lack shielding, UTP cables are vulnerable to **Electromagnetic Interference (EMI)** / magnetic field interference.

---

## Cable Pinouts: Straight-Through vs. Crossover

### 10BASE-T and 100BASE-T
In `10BASE-T` and `100BASE-T`, two wire pairs are used: one pair transmits data (`Tx`) and the other receives data (`Rx`).

#### Straight-Through Cable
Used when connecting devices that transmit and receive on **opposite pins**:
* **PC $\leftrightarrow$ Switch:** ![[pc_to_switch10_100.jpg|767]]
* **Switch $\leftrightarrow$ Router:** ![[router_switch10_100.jpg|1079]]

#### Crossover Cable
Used when connecting **like devices** (or devices that transmit on the **same pins**), such as:
* Router $\leftrightarrow$ Router
* Router $\leftrightarrow$ PC
* Switch $\leftrightarrow$ Switch

![[crossoversmae.jpg|1081]]
![[crossoverdiff.jpg|997]]
![[devicepin.jpg]]

> [!tip] Auto MDI-X
> Previously, connecting devices with the wrong cable type (e.g., connecting a `Rx` pin to another `Rx` pin) caused communication to fail. Modern network interfaces feature **Auto MDI-X**, which automatically detects which pins the neighboring device is transmitting on and adjusts its own transmit/receive pins accordingly.

### 1000BASE-T and 10GBASE-T
* Unlike 10/100BASE-T, **all four wire pairs are bidirectional** (each pair can simultaneously transmit and receive data).

---

## Fiber Optic Cabling

![[opticfiber.png]]
![[fiberopticcable.png]]

* **How it works:** Transmits data as pulses of **light** over thin strands of glass fibers rather than electrical signals over copper.
* **Connectors:** Fiber connections typically use **two connectors** (duplex):
  1. One fiber/connector for **transmitting (`Tx`)**.
  2. One fiber/connector for **receiving (`Rx`)**.

### Cable Structure
![[fiberarch.png]]
* **Protective Buffer:** Surrounds the cladding and core; responsible for protecting the fragile glass fiber from breaking or damage.

### Types of Fiber Optic Cables
1. **Single-Mode Fiber (SMF)**
2. **Multimode Fiber (MMF)**

![[fibertable.png]]

---

## Copper vs. Fiber Comparison

![[compare.png]]