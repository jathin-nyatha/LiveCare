# Design Decisions

## 1. Why Isolation Forest?

Livestock anomaly data is difficult to label reliably in real farm environments. Since abnormal cases are rare and labelled anomaly datasets are limited, LiveCare uses Isolation Forest for unsupervised anomaly detection. This allows the system to detect unusual health behaviour without requiring large labelled datasets.

## 2. Why Firebase Realtime Database?

Firebase Realtime Database was chosen for low-latency telemetry streaming between the ESP32 and dashboard. It simplifies real-time ingestion, timestamped cloud logging, and fast retrieval for live monitoring.

## 3. Why Streamlit for Monitoring?

Streamlit provides a fast and lightweight way to build an operational dashboard for live telemetry, anomaly scoring, and health monitoring. It is suitable for rapid prototyping and easy to deploy for demonstration.

## 4. Why Edge Preprocessing?

Preprocessing sensor data on the ESP32 reduces noisy telemetry, lowers unnecessary cloud writes, and improves the quality of packets sent to the anomaly detection pipeline.

## 5. Why Unsupervised Detection Instead of Classification?

Supervised classification requires labelled healthy vs diseased livestock datasets, which are difficult to collect at scale. Unsupervised anomaly detection is more practical for early-stage livestock monitoring systems.
