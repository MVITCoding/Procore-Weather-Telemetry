# Weather Log Automation

This repository automates the ingestion of weather data from the AccuWeather API and posts it into Procore Weather Logs.

---

## 📌 Overview

This pipeline:
- Retrieves weather data from AccuWeather
- Transforms the response into Procore-compatible format
- Sends a POST request to Procore Weather Log API
- Can be scheduled or triggered automatically

---

## 🔄 End-to-End Flow

```mermaid
flowchart LR
    A[AccuWeather API] --> B[Extract Weather Data]
    B --> C[Transform Payload]
    C --> D[POST Request]
    D --> E[Procore Weather Log]
