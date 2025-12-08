<div align="center">

# 🌾 LoRa Smart Agriculture Dashboard
### Powered by **Cubecell HTCC-AB01** & **Node.js**

<p>
<a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" /></a>
<a href="https://expressjs.com/"><img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express" alt="Express.js" /></a>
<a href="https://socket.io/"><img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white" alt="Socket.IO" /></a>
<a href="https://www.chartjs.org/"><img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white" alt="Chart.js" /></a>
<a href="https://leafletjs.com/"><img src="https://img.shields.io/badge/Leaflet-1D394C?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" /></a>
<a href="https://heltec.org/project/htcc-ab01/"><img src="https://img.shields.io/badge/Cubecell%20HTCC--AB01-orange?style=for-the-badge" alt="Cubecell" /></a>
</p>


<br/>

<p>
  <b>Real-time monitoring</b> • <b>Long Range LoRa</b> • <b>Geospatial Tracking</b> • <b>Historical Analytics</b>
</p>

</div>

---

## 📖 Project Overview

This project enables **real-time precision agriculture** by leveraging the **Heltec Cubecell HTCC-AB01** LoRa module. It bridges the gap between remote field sensors and actionable data, transmitting environmental metrics over long distances to a centralized Node.js dashboard.

> **Why Cubecell?** We utilize the HTCC-AB01 for its ultra-low power consumption and integrated LoRaWAN capabilities, ensuring the field nodes can run on batteries for extended periods while maintaining connectivity.

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🌡️ **Live Monitoring** | Instantaneous display of **Temperature**, **Humidity**, **Soil Moisture**, and **Air Quality** (MQ-135). |
| 🗺️ **Geospatial Tracking** | Integrated **Leaflet Map** for precise device location using live GPS coordinates (Lat/Lon). |
| 📶 **Signal Diagnostics** | Tracks network health with **RSSI** and **SNR** (Signal-to-Noise Ratio) to ensure reliable LoRa connectivity. |
| 📊 **Historical Trends** | Interactive line charts (via **Chart.js**) visualizing the rolling history of the last 50 readings. |
| 🔒 **Secure Access** | Session-based login protection to prevent unauthorized access to the farm controls. |

---

## 🛠️ Technology & Hardware Stack

<div align="center">

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **LoRa Module** | **Cubecell HTCC-AB01** | Microcontroller & LoRa transceiver (Field Node & Receiver). |
| **Backend** | **Node.js** & **Express.js** | Server logic, API routing, and data processing. |
| **Communication** | **SerialPort** | Low-level USB data streaming from the Cubecell Receiver. |
| **Real-time** | **Socket.IO** | WebSocket connection for push notifications to the UI. |
| **Frontend** | **HTML5/CSS3/JS** | Responsive design and client-side visualization. |

</div>

---

## 💻 Setup and Installation

### Prerequisites
* **Node.js** (LTS version recommended)
* **Cubecell HTCC-AB01** (Configured as Receiver/Gateway)
* **Git**

### 🔧 Installation Steps

**1. Clone the Repository**
```bash
git clone [https://github.com/SecByHasaan/lora-smart-agriculture-dashboard.git](https://github.com/SecByHasaan/lora-smart-agriculture-dashboard.git)
cd lora-smart-agriculture-dashboard
```
**2. Configure Serial Port**
* Open `server.js` and locate the `SerialPort` configuration (~ line 38).
* Crucially update the `path` value** (`'COM4'`) to match the port of your LoRa Gateway (e.g., `COM3`, `/dev/ttyUSB0` on Linux, etc).
