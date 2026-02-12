# 🛰️ Strangr | Real-Time P2P Matchmaking & Video Discovery

**Strangr** is a high-concurrency, random video-chat platform built to demonstrate the power of **WebRTC** and **Redis-based matchmaking**. By offloading video data to a peer-to-peer (P2P) network, Strangr achieves zero-cost media streaming while maintaining a highly responsive signaling layer.

---



![License](https://img.shields.io/badge/license-MIT-blue.svg)
![WebRTC](https://img.shields.io/badge/Protocol-WebRTC-orange)
![Redis](https://img.shields.io/badge/Queue-Redis-red)
![Node.js](https://img.shields.io/badge/Backend-Node.js-green)

---

## 🏗️ System Architecture

Strangr operates using a "Separation of Concerns" model between its **Control Plane** (Signaling) and **Data Plane** (Media).



### 1. Matchmaking (The Waiting Room)
To handle rapid user pairing without race conditions, Strangr utilizes **Atomic Redis Operations**.
- Users are pushed into a Redis `Set`.
- A background worker performs an atomic `SPOP` to pull two unique IDs.
- This ensures $O(1)$ pairing complexity even as user numbers scale.

### 2. Signaling (The Handshake)
Since peers cannot "find" each other on the open internet, a **Node.js + Socket.io** server acts as a relay for session metadata:
- **SDP Exchange:** Peers trade Session Description Protocol objects to agree on codecs.
- **ICE Trickling:** Peers exchange network candidates (IP/Port) via STUN servers to bypass NAT firewalls.

### 3. Media Stream (Direct P2P)
Once the handshake is complete, the server exits the loop. Video and audio flow directly between browsers using **SRTP (Secure Real-time Transport Protocol)**, ensuring privacy and zero server bandwidth usage.

---

## 🛠️ Tech Stack

- **Frontend:** Next.js 15, Tailwind CSS, Zustand (State)
- **Real-Time:** WebRTC API, Socket.io (Client)
- **Backend:** Node.js (TypeScript), Socket.io (Server)
- **Infrastructure:** Redis (Upstash), Google STUN Servers
- **AI/Moderation:** TensorFlow.js + NSFWJS (Client-side)

---

## 🛡️ Technical Challenges & Solutions

### **The "NAT Traversal" Problem**
**Challenge:** Most home routers block incoming P2P requests by default.
**Solution:** Integrated **Interactive Connectivity Establishment (ICE)**. The system uses STUN servers to discover public IP addresses and falls back to a TURN relay for users on symmetric NATs or corporate firewalls.

### **Matching Race Conditions**
**Challenge:** In a high-traffic environment, two pairing requests might attempt to grab the same user at the same millisecond.
**Solution:** Leveraged **Redis Atomic Sets**. By using `SPOP`, the database engine guarantees that an ID is only returned once, eliminating double-matching bugs without the need for expensive row-locking in a traditional DB.

---

## 🚦 Getting Started

### Prerequisites
- Node.js (v18+)
- A free [Upstash Redis](https://upstash.com/) account.

### Installation
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/kaowastaken/strangr.git](https://github.com/kaowastaken/strangr.git)
   cd strangr