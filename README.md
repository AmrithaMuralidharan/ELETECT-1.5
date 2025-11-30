# EleTect-Signage

> Signage / alert node for wildlife-vehicle conflict monitoring — listens for elephant alerts, blinks a signage LED, and reports vehicle detections over LoRa.

## 🎯 Project Overview

EleTect-Signage is a compact “signage node” designed for outdoor deployment in wildlife-prone areas. Its responsibilities:

- Listen over LoRa for “elephant” alert messages from a base / detection node.  
- When an elephant alert is received — blink a red signage LED for 40 seconds to warn/alert people nearby.  
- Use a local camera + AI (via Seeed Studio Grove Vision AI V2) to monitor the road. If a vehicle (car / bus / truck) is detected with sufficient confidence, uplink a “vehicle” event over LoRa so the central node (or other nodes) can log / act on it.  

This makes it suitable as part of a distributed, low-power, mesh / LoRa-based wildlife-vehicle conflict mitigation system (especially in remote / low-connectivity regions).

## 📦 Hardware & Software Components

- XIAO ESP32S3 — microcontroller board (Signage node)  
- Grove Vision AI V2 — for on-device object detection (vehicle detection)  
- Grove LoRa-E5 (or equivalent LoRa module) — for wireless communication between nodes  
- MOSFET + LED (red signage LED) — for visual alert  
- Arduino / C++ (uses Arduino framework + Seeed_Arduino_SSCMA library)  

Optional (but recommended): weatherproof enclosure, power supply (battery / solar) for real world deployment.

## 🛠 How It Works

1. On boot: initialize LoRa UART, initialize Vision AI UART, configure LED pin.  
2. Main loop:  
   - Poll the LoRa serial port for incoming messages. If a message containing "elephant" (case-insensitive) is received → activate signage (LED blinking) for 40 seconds since last alert.  
   - Periodically invoke the Vision AI model (every ~800 ms); if a “vehicle” (or similar: car, bus, truck) is detected above confidence threshold → send a JSON-formatted uplink over LoRa indicating a vehicle event (with score & timestamp).  
   - Maintain a cooldown (~10 s) so vehicle events are not spammed repeatedly if the same vehicle remains in frame.
