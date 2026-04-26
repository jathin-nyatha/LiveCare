# LiveCare: IoT-Based Livestock Health Monitoring System

## Problem Statement

Livestock health monitoring on most farms still depends on manual observation, which is slow, inconsistent, and often too late to detect early signs of illness. Cattle frequently mask symptoms such as stress, infection, fatigue, or respiratory distress until the condition becomes severe.

LiveCare addresses this problem through a real-time IoT-based livestock health monitoring system that continuously tracks physiological, behavioural, and environmental signals using non-invasive sensors. The system detects abnormal health patterns early, classifies risk levels, and sends alerts to farmers for timely intervention.

This reduces dependency on manual checks, improves disease response time, and supports smarter livestock management in modern agriculture.

## Solution Overview

LiveCare is an IoT-based smart livestock monitoring system designed to track cattle health in real time using multimodal sensing, edge processing, cloud logging, and anomaly detection.

The system collects physiological signals (heart rate, SpO₂, body temperature), behavioural patterns (activity, posture, rumination), and environmental conditions (ambient temperature, humidity) through wearable and stall-mounted sensors connected to an ESP32.

Sensor data is preprocessed on-device, streamed to Firebase in real time, and analyzed using an Isolation Forest anomaly detection model. A Streamlit dashboard visualizes live telemetry, health status, and anomaly alerts for rapid farmer intervention.

This enables continuous health surveillance, early anomaly detection, and low-cost smart livestock monitoring at farm scale.

## System Architecture

LiveCare follows a layered IoT architecture for continuous livestock monitoring and anomaly detection.

**Data Flow Pipeline**  
Sensors → ESP32 Edge Node → Firebase RTDB → ML Inference Engine → Streamlit Dashboard → Farmer Alerts

### Architecture Layers

**1. Sensor Layer**  
Collects real-time physiological, behavioural, and environmental signals from livestock using onboard sensors.

- MAX30100 → Heart Rate, SpO₂
- DS18B20 / Body Sensor → Body Temperature
- MPU6050 → Activity, Posture
- DHT22 → Ambient Temperature, Humidity
- GPS → Location Tracking

**2. Edge Processing Layer (ESP32)**  
The ESP32 acts as the edge node and performs:

- real-time sensor acquisition
- signal preprocessing and smoothing
- posture/activity extraction
- threshold-based health checks
- packet formatting for cloud upload

**3. Cloud Layer (Firebase RTDB)**  
Processed telemetry is streamed to Firebase in real time for centralized logging and retrieval.

- real-time sensor packet storage
- timestamped livestock logs
- cloud-accessible health telemetry

**4. Intelligence Layer (ML Inference)**  
Incoming sensor packets are evaluated using an Isolation Forest anomaly detection model.

- feature scaling
- anomaly scoring
- healthy vs abnormal classification

**5. Application Layer (Streamlit Dashboard)**  
The dashboard provides live operational visibility for farmers and operators.

- live sensor monitoring
- anomaly score visualization
- healthy / unhealthy status
- alert display and manual packet simulation

## Features

- Real-time livestock health monitoring using IoT sensors
- Continuous tracking of heart rate, SpO₂, body temperature, and movement
- Behavioural monitoring through posture and activity detection
- Ambient environmental monitoring (temperature and humidity)
- Edge-side preprocessing using ESP32
- Real-time cloud logging with Firebase RTDB
- Isolation Forest based anomaly detection
- Live anomaly scoring and health classification
- Streamlit dashboard for monitoring and alert visualization
- Manual healthy / unhealthy packet injection for ML testing
- Real-time anomaly alerts for abnormal livestock conditions

## Tech Stack

### Edge Device

- ESP32

### Sensors

- MAX30100 (Heart Rate, SpO₂)
- MPU6050 (Motion, Posture)
- DS18B20 (Body Temperature)
- DHT22 (Ambient Temperature, Humidity)
- GPS Module

### Backend / Cloud

- Firebase Realtime Database

### Machine Learning

- Scikit-learn
- Isolation Forest
- StandardScaler
- Pandas
- Joblib

### Frontend / Dashboard

- Streamlit

### Programming

- Python
- Embedded C++

### Alerts / Monitoring

- Firebase Logging
- Dashboard-based anomaly alerts

## Project Structure

```text
LiveCare/
│
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
│
├── app.py                         # Streamlit dashboard
├── training_ai.ipynb              # Model training notebook
├── livecare_isolation_forest.pkl  # Trained anomaly detection model
├── scaler.pkl                     # Feature scaler
│
├── firmware/
│   └── livecare_esp32.ino         # ESP32 firmware
│
├── data/
│   └── sample_sensor_data.csv     # Sample telemetry packets
│
├── assets/
│   ├── architecture.png
│   ├── dashboard.png
│   ├── healthy-output.png
│   ├── anomaly-alert.png
│   └── hardware-setup.jpg
│
└── docs/
    └── design-decisions.md
```

## Setup Instructions

### Prerequisites

- Python 3.9+
- ESP32 board
- Firebase Realtime Database
- Streamlit
- Required sensors (MAX30100, MPU6050, DS18B20, DHT22, GPS)

### 1. Clone the Repository

```bash
git clone https://github.com/jathin-nyatha/LiveCare.git
cd LiveCare
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Environment

Create a .env file in the project root and add your Firebase credentials:

```env
FIREBASE_CREDENTIALS_PATH=your-firebase-adminsdk.json
FIREBASE_DB_URL=your-firebase-realtime-db-url
```

### 4. Run the Streamlit Dashboard

```bash
streamlit run app.py
```

### 5. Flash ESP32 Firmware

- Open `firmware/livecare_esp32.ino` in Arduino IDE
- Update WiFi and Firebase credentials
- Select ESP32 board and upload firmware

### 6. Expected Workflow

- ESP32 collects and preprocesses sensor data
- telemetry is pushed to Firebase RTDB
- Streamlit fetches live packets
- Isolation Forest scores incoming data
- dashboard displays health status and anomaly alerts

## Sample Input / Output

### Sample Input (Healthy Packet)

```json
{
  "heart_rate": 62.0,
  "temperature_body": 38.6,
  "spo2": 98.5,
  "accel_x": 0.05,
  "accel_y": 0.02,
  "accel_z": 9.81,
  "gyro_pitch": 2.0,
  "temperature_ambient": 26.0,
  "env_humidity": 55.0
}
```

**Expected Output**

- Anomaly Score: Positive
- Health Status: Healthy
- Alert: No anomaly detected

### Sample Input (Anomalous Packet)

```json
{
  "heart_rate": 96.0,
  "temperature_body": 41.2,
  "spo2": 93.0,
  "accel_x": 0.35,
  "accel_y": 0.2,
  "accel_z": 9.6,
  "gyro_pitch": 8.5,
  "temperature_ambient": 40.0,
  "env_humidity": 85.0
}
```

**Expected Output**

- Anomaly Score: Negative
- Health Status: Anomalous
- Alert: Anomaly detected

## Screenshots

### System Architecture

![System Architecture](assets/architecture.png)

### Live Dashboard

![Live Dashboard](assets/dashboard.png)

### Healthy Packet Output

![Healthy Output](assets/healthy-output.png)

### Anomaly Detection Alert

![Anomaly Alert](assets/anomaly-alert.png)

## Engineering Decisions

### Why Isolation Forest?

Isolation Forest was chosen because livestock anomaly data is sparse and difficult to label. It works well for unsupervised anomaly detection, making it suitable for identifying abnormal livestock health patterns without requiring a large labelled dataset.

### Why Firebase Realtime Database?

Firebase RTDB provides low-latency cloud synchronization, making it suitable for streaming live telemetry packets from the ESP32 and retrieving them in real time for dashboard monitoring.

### Why Streamlit?

Streamlit was chosen for fast prototyping and operational visibility. It allows rapid deployment of an interactive monitoring dashboard with minimal overhead.

### Why Edge Preprocessing?

Preprocessing on the ESP32 reduces noisy telemetry, lowers unnecessary cloud writes, and improves the quality of packets used for anomaly detection.

## Future Improvements

- Edge-side ML inference on ESP32
- Time-series forecasting for predictive health alerts
- Multi-animal herd monitoring dashboard
- Mobile push notifications for critical anomalies
- Veterinarian recommendation engine
- Long-term livestock health analytics
- LoRa / GSM support for remote farm deployment
- Solar-powered edge node for field usage
