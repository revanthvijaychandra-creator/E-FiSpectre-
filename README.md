# E-fiSpectre
👻 E-fiSpectre: Wi-Fi Spectre Analysis Motion Detection 🛜  A spooky-smart motion detection system leveraging Wi-Fi CSI (Channel State Information) with seamless Home Assistant integration via ESPHome 🌐


# 🛜 E-fiSpectre 👻
**Advanced Motion Detection via Wi-Fi Spectral Analysis (CSI)**

[![License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-ESP32-orange.svg)](https://esphome.io)

**E-fiSpectre** is a non-invasive motion detection system that leverages Channel State Information (CSI) from standard Wi-Fi signals. By analyzing signal fluctuations on the edge, it turns a standard ESP32 microcontroller into a highly sensitive presence sensor—without cameras, microphones, or wearables.

---

## 📑 Table of Contents
- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Mathematical Model](#mathematical-model)
- [Hardware Requirements](#hardware-requirements)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Future Scope](#future-scope)
- [License](#license)
- [Author](#author)

---

## 🚀 Project Overview

**E-fiSpectre** solves the privacy and cost issues associated with traditional home security systems. Instead of using video feeds or expensive PIR sensors (which often fail to detect stationary subjects), this system monitors the physical "disturbance" of Wi-Fi waves caused by human movement.

### Why E-fiSpectre?
1.  **Privacy First:** No cameras or microphones. It only "sees" signal waves.
2.  **Edge Analytics:** Data is processed locally on the ESP32 using efficient mathematical algorithms.
3.  **Cost-Effective:** Runs on standard hardware (~$10 ESP32-S3/C6).
4.  **Through-Wall Detection:** Unlike PIR sensors, Wi-Fi signals can detect motion through obstacles.

---

## 🌟 Key Features

* **Real-time Detection:** Immediate response to movement within the Wi-Fi field.
* **Auto-Calibration:** Uses the NBVI (Normalized Baseline Variability Index) algorithm to automatically select the best Wi-Fi subcarriers for the specific room environment.
* **Home Assistant Native:** Seamless integration via ESPHome API.
* **Adjustable Sensitivity:** User-configurable thresholds to filter out noise vs. actual human motion.

---

## 🧮 Mathematical Model

This project moves away from heavy Machine Learning training models, opting instead for a pure signal processing approach for efficiency on low-power devices.

1.  **CSI Data Extraction:** Captures the raw Channel State Information from the Wi-Fi packets.
2.  **NBVI Algorithm:** Automatically selects the most sensitive subcarriers while ignoring noisy ones.
3.  **MVS (Moving Variance Segmentation):** Calculates the variance of the signal amplitude over a sliding window to distinguish between `IDLE` states and `MOTION` states.
4.  **Hampel Filter:** Removes outliers caused by signal packet loss or sudden RF interference.

---

## 🛠 Hardware Requirements

To replicate **E-fiSpectre**, you need:

| Component | Recommendation | Notes |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32-S3 or ESP32-C6 | S3 is recommended for better AI/DSP instruction sets. |
| **Wi-Fi Router** | Any 2.4GHz Router | Standard home router works; no special config needed. |
| **Power Supply** | 5V USB-C | Standard phone charger or power bank. |
| **Host System** | Raspberry Pi / PC | To run Home Assistant (optional but recommended). |

---

## 🏗 System Architecture

The data pipeline runs entirely on the "Edge" (the ESP32 device):

```mermaid
graph TD
    A[Raw CSI Data] --> B[Gain Lock AGC]
    B --> C[Auto-Calibration NBVI]
    C --> D[Normalization]
    D --> E[Hampel Filter]
    E --> F[MVS Algorithm]
    F --> G{Motion Detected?}
    G -->|Yes| H[Trigger Home Assistant Binary Sensor]
    G -->|No| I[Standby]

```

### Optimal Placement

For best results, place the ESP32 sensor **3 to 8 meters** away from the Wi-Fi router, elevated at table height (approx 1-1.5m).

---

## 📥 Installation & Usage

1. **Clone the Repository:**
```bash
git clone https://github.com/revanthvijaychandra-creator/E-fiSpectre

```


2. **Configure YAML:**
Update the `secrets.yaml` with your Wi-Fi credentials and API keys.
3. **Flash the Device:**
Use ESPHome to compile and upload the firmware to your ESP32.
```bash
esphome run espectre.yaml

```


4. **Integration:**
The device will be auto-discovered by Home Assistant. Add it to your dashboard to see real-time motion data.

---

## 🔮 Future Scope

This project lays the foundation for advanced wireless sensing. Future updates aim to include:

* **Gestures Recognition:** Detecting hand swipes to control smart devices.
* **Fall Detection:** Identifying sudden drops in signal patterns for elderly care.
* **People Counting:** Estimating the number of occupants based on signal density.
* **Cloud Analytics:** Offloading historical data for long-term pattern analysis.

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0 (GPLv3)**. You are free to use, modify, and distribute this software in compliance with the license.

---

## 👨‍💻 Author

**Vijay Chandra**
*B.Tech Student | IoT & Data Analytics*

* **GitHub:https://github.com/revanthvijaychandra-creator

---

*Based on the open-source research and concepts of Wi-Fi Sensing.
