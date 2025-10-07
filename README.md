[Uploading README.md…]()
# 🏭 Smart Industrial Monitoring System (Industry 4.0)

## 🧠 Project Overview
This project implements an **Industry 4.0 intelligent monitoring system** based on an **STM32F407G1** microcontroller, combining **IoT communication**, **AI-based vibration analysis**, and **real-time visualization** through **Node-RED**.

The system monitors an industrial machine’s **temperature** and **vibration patterns** using sensors connected to the STM32 board.
An **AI model (NanoEdge AI)** runs locally on the STM32 to detect abnormal vibration patterns, while data is sent via **ESP32 (Wi-Fi)** to a **Node-RED dashboard** through the **MQTT protocol**.

---

## ⚙️ System Architecture

```
Machine → Sensors (Vibration, Temperature) → STM32F407G1 (NEAI Model)
        → ESP32 (Wi-Fi) → MQTT Broker → Node-RED Dashboard → Alerts
```

---

## 🧩 Components Used

| Component | Function |
|------------|-----------|
| **STM32F407G1** | Main MCU for data processing and embedded AI |
| **MPU6050 / ADXL345** | Vibration sensor |
| **LM35 / DHT11** | Temperature sensor |
| **ESP32** | Wi-Fi module for MQTT communication |
| **Mosquitto** | MQTT broker |
| **Node-RED** | Visualization dashboard and data processing |
| **NanoEdge AI Studio** | AI model creation and deployment on STM32 |

---

## 🧠 AI Integration (NanoEdge AI)
1. **Data Collection**: Record vibration signals from the sensor under normal and faulty conditions.
2. **Model Creation**: Use *NanoEdge AI Studio* to generate an anomaly detection model.
3. **Deployment**: Export the `.lib` file and integrate it into your STM32CubeIDE project.
4. **Inference**: The STM32 detects anomalies locally and sends diagnostic results via UART → ESP32 → MQTT.

---

## 🌐 IoT Communication

### **MQTT Topics**
| Topic | Description |
|--------|-------------|
| `factory/temperature` | Real-time temperature data |
| `factory/vibration` | Vibration data and AI score |
| `factory/alert` | Alerts triggered by abnormal patterns |

### **Node-RED Flow**
1. **MQTT Input Nodes** → Subscribe to sensor topics.
2. **Dashboard Nodes** → Display temperature, vibration, and AI status in real-time.
3. **Logic Node** → Triggers alerts (sound/email/Telegram) when anomalies are detected.

---

## 🖥️ Node-RED Dashboard Setup

1. Install **Node-RED**
   ```bash
   npm install -g --unsafe-perm node-red
   ```
2. Launch the server
   ```bash
   node-red
   ```
3. Open your browser → `http://localhost:1880`
4. Install the dashboard if not already:
   - Menu → “Manage Palette” → Install → `node-red-dashboard`
5. Create UI elements (charts, gauges, text indicators).

---

## 🔌 Connections

| Device | Connection Type | Description |
|--------|-----------------|--------------|
| Vibration Sensor | I²C / SPI | Connected to STM32 |
| Temperature Sensor | ADC | Connected to STM32 analog pin |
| ESP32 | UART | Communicates with STM32 for MQTT transmission |
| PC / Node-RED | Wi-Fi | Connected to MQTT broker |

---

## 🔧 Software Requirements

- **STM32CubeIDE** (for firmware development)
- **NanoEdge AI Studio** (for AI model training)
- **Node-RED** (for dashboard)
- **Mosquitto MQTT Broker**
- **Python (optional)** for initial data preprocessing

---

## 🧰 Folder Structure

```
📦 SmartFactoryMonitoring
 ┣ 📁 stm32_code
 ┃ ┣ main.c
 ┃ ┗ neai_model.lib
 ┣ 📁 esp32_code
 ┃ ┗ esp32_mqtt_client.ino
 ┣ 📁 node_red
 ┃ ┗ flow.json
 ┣ 📁 docs
 ┃ ┗ schema_synoptique.png
 ┣ 📄 README.md
 ┗ 📄 LICENSE
```

---

## 🚀 How to Run

1. Flash STM32 with firmware (including NEAI model).
2. Flash ESP32 with Wi-Fi + MQTT client code.
3. Start Mosquitto broker on your PC.
4. Launch Node-RED dashboard.
5. Observe real-time data and AI anomaly alerts.

---

## 🎯 Objectives

- Monitor industrial parameters (temperature & vibration).
- Use AI (NanoEdge AI) for **predictive maintenance**.
- Enable **real-time visualization and alerts** via IoT.
- Demonstrate a **complete Industry 4.0 prototype** using embedded intelligence.

---

## 📊 Example Dashboard

> The dashboard displays:
> - Real-time temperature and vibration graphs
> - AI anomaly detection score
> - Machine health indicator
> - Automatic alerts (via color or notification)

---

## 👨‍💻 Contributors
- **Sami Oueslati** – System Design, STM32 & IoT Integration
- Open for collaboration and improvements 💡

---

## 📜 License
This project is licensed under the **MIT License**.
Feel free to reuse and modify with attribution.
