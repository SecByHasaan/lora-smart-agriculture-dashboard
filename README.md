# 🌾 LoRa Smart Agriculture Dashboard

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express)](https://expressjs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white)](https://www.chartjs.org/)
[![Leaflet](https://img.shields.io/badge/Leaflet-1D394C?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com/)

---

## 🚀 Project Overview

This project implements a **real-time monitoring dashboard** for a smart agriculture system, leveraging **LoRa (Long Range) wide area network technology** to transmit sensor data over long distances to a central gateway.

The dashboard provides a visual interface for tracking critical environmental parameters and device health, offering immediate insights for farm optimization.

### ✨ Key Features

* **Real-time Sensor Monitoring:** Instantaneous display of **Temperature**, **Humidity**, **Soil Moisture**, and **Air Quality** (MQ-135).
* **Geospatial Tracking:** Integrated **Leaflet Map** 🗺️ for precise device location using live GPS coordinates (Latitude/Longitude).
* **Signal Diagnostics:** Tracks and displays LoRa network health with **RSSI** and **SNR** (Signal-to-Noise Ratio).
* **Historical Trends:** Interactive line charts (using **Chart.js**) show the rolling history of the last 50 readings for key metrics.
* **Secure Access:** Implements **session-based login** protection to secure the dashboard interface.

---

## 🛠️ Technology Stack

This project is built on a modern full-stack JavaScript environment (MERN-style frontend visualization without the database).

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | **Node.js** & **Express.js** | Core server logic, routing, and REST API functionality. |
| **Device Comm.** | **SerialPort** | Handles direct, low-level data streaming from the LoRa Gateway (e.g., via COM port). |
| **Real-time** | **Socket.IO** | Establishes a WebSocket connection for efficient data push notifications to the client. |
| **Frontend** | **HTML5**, **CSS3**, **JavaScript** | Structure, modern responsive design, and client-side logic. |

---

## 💻 Setup and Installation

### Prerequisites
* Node.js (LTS version recommended)
* A LoRa Gateway device connected via a serial port.
* Git (installed and configured - *per previous steps*)

### 🔧 Steps

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/SecByHasaan/lora-smart-agriculture-dashboard.git](https://github.com/SecByHasaan/lora-smart-agriculture-dashboard.git)
    cd lora-smart-agriculture-dashboard
    ```

2.  **Install Dependencies:**
    ```bash
    npm install
    ```

3.  **Configure Serial Port:**
    * Open `server.js` and locate the `SerialPort` configuration (~ line 38).
    * **Crucially update the `path` value** (`'COM4'`) to match the port of your LoRa Gateway (e.g., `COM3`, `/dev/ttyUSB0` on Linux, etc.).

4.  **Start the Server:**
    ```bash
    npm start
    ```

5.  **Access the Dashboard:**
    * Open your browser to `http://localhost:3000`.
    * **Login Credentials:**
        * Username: `admin`
        * Password: `admin123`

---

## 📡 Data Protocol (Expected Serial Format)

The `server.js` parser relies on the LoRa device sending data in this consistent, space-separated format:

`Data: TEMP:25.1 HUM:60.5 MOISTURE:80 MQ135:500 LAT:30.0000 LON:70.0000 RSSI:-100 SNR:12.5`
