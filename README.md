# 📍 Bigool: Real-Time Background Location Tracking Engine & Enterprise Field Force Automation

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Google Play](https://img.shields.io/badge/Google%20Play-500%2B%20Downloads-blue.svg)](https://play.google.com/store/apps/details?id=in.bigool.geo)
[![Website](https://img.shields.io/badge/Website-bigool.in-orange.svg)](https://bigool.in)
[![Language](https://img.shields.io/badge/Language-Java-orange.svg)](https://www.java.com)
[![Backend](https://img.shields.io/badge/Backend-PHP%20%26%20MySQL-blue.svg)](https://bigool.in)
[![License](https://img.shields.io/badge/License-Proprietary-red.svg)](https://bigool.in)

**Bigool** ([bigool.in](https://bigool.in)) is an enterprise workforce management and location telemetry platform deployed in production under **MGN DIGITECH**, currently actively serving **500+ users** on the **Google Play Store**.

---

> ⚠️ **Proprietary Software Notice**: This repository contains public architecture documentation, Android manifest declarations, and structural component layouts for the **Bigool Engine**. Core proprietary backend API keys, production database credentials, and commercial distribution modules are omitted in compliance with enterprise security deployment policies.

---

## ✨ Key Features

- 🔋 **Battery-Optimized Background Tracking:** Android **Foreground Service** (`FOREGROUND_SERVICE_LOCATION`) with persistent notification indicators to ensure transparent, continuous tracking while reducing battery consumption by up to **40%**.
- 📶 **Resilient Offline Data Buffering:** Local SQLite database queue (`DatabaseHelper`) paired with an automated `NetworkStateChecker` receiver to buffer location payloads during cellular connectivity drops and auto-sync on network recovery.
- 🤳 **GPS-Verified Selfie Attendance:** Prevents proxy attendance by pairing real-time camera captures with GPS coordinates verified against enterprise geofences.
- 📊 **Live Telemetry & Route Playback Dashboard:** Enterprise web dashboard ([bigool.in](https://bigool.in)) for live employee telemetry monitoring, historical route replays, daily work reporting (DWR), and mileage reimbursement calculation.

---

## 🛠️ Technology Stack

| Component | Technology |
| :--- | :--- |
| **Android Client** | Java, Android SDK (API 24+), Android Foreground Service, SQLite / Room |
| **Backend REST Services** | PHP 8.x, Apache Web Server, JSON Serialization |
| **Database** | MySQL Relational Engine, Spatial Indexing |
| **Web Admin Portal** | [https://bigool.in](https://bigool.in) (HTML5, CSS3, JavaScript, Leaflet / Google Maps API) |
| **Distribution** | Google Play Store (**MGN DIGITECH**) |

---

## 🏗️ Architecture & Component Design

```
+-------------------------------------------------------------+
|                     Android Mobile Client                   |
|  +-----------------------+     +-------------------------+  |
|  | LocationService       |     | DatabaseHelper          |  |
|  | - Foreground Service  |     | - Local SQLite Queue    |  |
|  | - Adaptive Sampling   |     | - Offline Storage       |  |
|  +-----------+-----------+     +------------+------------+  |
|              |                              |               |
|              +--------------+---------------+               |
|                             |                               |
|                             v                               |
|              +------------------------------+               |
|              | NetworkStateChecker          |               |
|              | - Connectivity Receiver      |               |
|              | - Batch Sync Engine          |               |
|              +--------------+---------------+               |
+-----------------------------|-------------------------------+
                              |
                              v (HTTPS REST API)
+-------------------------------------------------------------+
|              Backend Server & Enterprise Portal             |
|  +--------------------+             +--------------------+  |
|  | PHP REST APIs      |  =======>   | MySQL Database     |  |
|  +---------+----------+             +--------------------+  |
|            |                                                |
|            v                                                |
|  +-------------------------------------------------------+  |
|  | Enterprise Admin Web Dashboard (https://bigool.in)     |  |
|  +-------------------------------------------------------+  |
+-------------------------------------------------------------+
```

---

## 🌐 Official Links

- **Official Website:** [https://bigool.in](https://bigool.in)
- **Google Play Store Listing:** [Bigool on Google Play](https://play.google.com/store/apps/details?id=in.bigool.geo) (**500+ Downloads**)

---

## 👨‍💻 Author & Developer

* **Atharv Vijay Naik**
* **M.Tech Computer Science and Engineering, IIT Bombay**
* **GitHub:** [@atharv3903](https://github.com/atharv3903)
