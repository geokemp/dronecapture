# dronecapture

**Tactical drone detection and tracking system.**

Detects FAA Remote ID enabled drones via WiFi NaN and BLE passive sniffing, streams detections over MQTT, and displays them live on a command center dashboard with map, pilot location, and signal data.

---

## System Overview

```
DJI / FAA Remote ID Drones
        ↓ WiFi NaN (802.11 Beacon) + BLE (UUID 0xFFFA)
DRODAR Node — Raspberry Pi Zero 2W
        ↓ MQTT JSON detections
NAS — Mosquitto + DroneCapture Server
        ↓ WebSocket
DroneCapture Dashboard (browser)
```

---

## Components

| Component | Description |
|-----------|-------------|
| **DRODAR** | Raspberry Pi Zero 2W sniffer — WiFi NaN + BLE dual detection |
| **drodar.py** | Python sniffer — Scapy + bleak, full ASTM F3411 parser |
| **DroneCapture Server** | Node.js backend — MQTT subscriber, WebSocket, REST API, PostgreSQL |
| **DroneCapture Dashboard** | Tactical web dashboard — live map, detection feed, drone details |

---

## Detection Protocols

| Protocol | Standard | OUI / UUID |
|----------|----------|------------|
| WiFi NaN Beacon | ASTM F3411 | `50:6F:9A` (DJI/ASTM), `FA:0B:BC` (Parrot) |
| BLE BT4 Legacy | ASTM F3411 | UUID `0xFFFA` |

---

## MQTT Payload

```json
{
  "drone_id": "FA37FKT7NP",
  "mac": "e4:66:e5:c8:04:22",
  "protocol": "BLE",
  "manufacturer": "DJI",
  "rssi": -56,
  "signal": "MEDIUM",
  "seen_count": 3,
  "via_node": "DRODAR-PI-01",
  "timestamp": "2026-04-06T12:23:01.138000+00:00",
  "status": "Ground",
  "lat": 33.1146528,
  "lng": -117.0952002,
  "alt_m": 227.5,
  "agl_m": null,
  "speed_ms": null,
  "heading": null,
  "pilot_lat": null,
  "pilot_lng": null,
  "op_alt_m": null
}
```

**MQTT Topics:**
- `dronecapture/detection/<MAC>` — drone detection
- `dronecapture/gateway/status` — DRODAR heartbeat every 30s

---

## Hardware

### DRODAR Sniffer Node
| Component | Details |
|-----------|---------|
| Board | Raspberry Pi Zero 2W |
| OS | Raspberry Pi OS Lite 64-bit |
| Built-in WiFi | wlan0 — LAN connection |
| USB WiFi | BL-M8822CU1 (Realtek RTL8812CU) — monitor mode |
| Driver | 88x2bu from morrownr (DKMS) |
| BLE | Built-in Broadcom via bleak |

### NAS / Server
| Component | Details |
|-----------|---------|
| NAS | Synology DS218+ |
| Broker | Mosquitto (Docker), port 1883 |
| Server | DroneCapture (Docker), port 1339 |

---

## Stack

| Layer | Technology |
|-------|------------|
| Sniffer | Python 3, Scapy, bleak, paho-mqtt |
| Broker | Mosquitto (Docker) |
| Backend | Node.js + Express + WebSocket |
| Database | PostgreSQL |
| Frontend | Vanilla HTML/CSS/JS, Leaflet.js |
| Runtime | Docker on Synology NAS |

---

## Repo Structure

```
dronecapture/
├── drodar/
│   └── drodar.py          # DRODAR sniffer script
├── server/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js          # Backend server
├── frontend/
│   └── index.html         # DroneCapture dashboard
├── docker-compose.yml
└── README.md
```

---

## Quick Start

### DRODAR Node
```bash
# Deploy drodar.py to Pi Zero 2W
scp drodar/drodar.py geokemp@drodar.local:~/drodar.py
ssh geokemp@drodar.local
sudo systemctl restart drodar
```

### DroneCapture Server
```bash
# Deploy on NAS
cd /volume1/docker/dronecapture
docker-compose up -d
```

### Monitor detections
```bash
mosquitto_sub -h 192.168.1.57 -p 1883 -t "dronecapture/#" -v
```

---

## Key Discoveries

- DJI broadcasts Remote ID in **WiFi Beacon frames** (subtype=8), not Action frames
- DJI BLE packets have a **2-byte wrapper prefix** before the ODID header — must skip to decode correctly
- Built-in Broadcom WiFi on Pi Zero 2W does **not** support monitor mode — requires Realtek USB adapter
- DRODAR scans **all 2.4GHz channels (1-13) + channel 149 (5GHz)** per ASTM F3411

---

## License

MIT
