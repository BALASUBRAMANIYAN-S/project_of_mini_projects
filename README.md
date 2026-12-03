# Mini Projects: Electronics and IoT

Dec 3, 2026 · @BALA

Four beginner mini projects with documents and diagrams. Each project is sold on Topmate as digital files.

**[Visit my Topmate →](https://topmate.io/bala2004)**

## Project list

| No. | Project | Controller | What it does | Buy |
| --- | --- | --- | --- | --- |
| 1 | [Piezo Energy Harvesting Phone Charger](#1-piezo-energy-harvesting-phone-charger) | None | Turns pressure on piezo discs into stored electricity (concept demo) | [₹149](https://topmate.io/bala2004/2439660) |
| 2 | [Gas Leakage Detection and Safety System](#2-gas-leakage-detection-and-safety-system) | Arduino Uno | Sounds a buzzer and switches off a bulb when gas leaks | [₹99](https://topmate.io/bala2004/1759860) |
| 3 | [IoT Smart Irrigation System](#3-iot-smart-irrigation-system) | ESP32 | Waters plants automatically, with phone control | [₹199](https://topmate.io/bala2004/2439646) |
| 4 | [Railway Wagon Load Monitoring and Alert System](#4-railway-wagon-load-monitoring-and-alert-system) | ESP32 | Detects a change in load weight and sends the GPS location | [₹249](https://topmate.io/bala2004/2439679) |

---

## 1. Piezo Energy Harvesting Phone Charger

<a href="https://topmate.io/bala2004/2439660"><img src="images/piezo-charger.jpg" width="420" alt="Piezo Phone Charger project banner"></a>

Learn how pressing a piezo disc makes electricity, and how that energy is converted and stored.

- **Main parts:** piezo discs, 1N4007 diodes, capacitor, zener diode, MP1584 buck module, TP4056 charger, 18650 cell, MT3608 boost module, USB socket
- **You get:** PDF document, block diagram, circuit schematic (this project needs no code)
- **Please note:** concept demo only. Piezo discs cannot really charge a phone. To show phone charging, charge the battery by USB first.

**[Buy on Topmate · ₹149 →](https://topmate.io/bala2004/2439660)**

---

## 2. Gas Leakage Detection and Safety System

<a href="https://topmate.io/bala2004/1759860"><img src="images/gas-leakage.jpg" width="420" alt="Gas Leakage Detection project banner"></a>

When the MQ-2 sensor detects gas, the buzzer turns on and the relay switches off the AC bulb.

- **Main parts:** Arduino Uno, MQ-2 gas sensor, buzzer, 5 V relay module, AC bulb and holder, 1 A fuse, closed plastic box, breadboard, jumper wires
- **You get:** PDF document, block diagram, circuit diagram, Arduino code
- **Please note:** learning project, not a certified safety device. A qualified person must do the 230 V wiring. Phone alerts need an extra NodeMCU board, and its code is not included.

**[Buy on Topmate · ₹99 →](https://topmate.io/bala2004/1759860)**

---

## 3. IoT Smart Irrigation System

<a href="https://topmate.io/bala2004/2439646"><img src="images/smart-irrigation.jpg" width="420" alt="Smart Irrigation System project banner"></a>

Waters plants automatically and lets you control the pump from your phone with Blynk. If the tank water is low, the pump stays off and the buzzer beeps.

- **Main parts:** ESP32, soil moisture sensor, HC-SR04 ultrasonic sensor, relay module, mini water pump, buzzer, two 18650 cells with 2S BMS, buck converter
- **You get:** PDF document, block diagram, circuit diagram, ESP32 code, Blynk setup steps
- **Please note:** handle lithium cells carefully and use the correct charger and protection board.

**[Buy on Topmate · ₹199 →](https://topmate.io/bala2004/2439646)**

---

## 4. Railway Wagon Load Monitoring and Alert System

<a href="https://topmate.io/bala2004/2439679"><img src="images/railway-wagon.jpg" width="420" alt="Railway Wagon Load Monitor project banner"></a>

If the load weight goes down (leak or theft) or up (extra load), the buzzer sounds, the LCD shows a warning and your phone gets the GPS location.

- **Main parts:** ESP32, load cell, HX711 module, LCD 16x2, NEO-6M GPS module, buzzer, USB power bank
- **You get:** PDF document, block diagram, circuit diagram, ESP32 code, Blynk setup and calibration steps
- **Please note:** small learning model for a few kilograms, not for a real railway wagon. Phone alerts need a Wi-Fi hotspot. GPS works poorly in tunnels and covered places.

**[Buy on Topmate · ₹249 →](https://topmate.io/bala2004/2439679)**

---

## Before you buy

- You get digital files only. **Hardware is not included.**
- Prices shown here are from Dec 3, 2026. The Topmate page shows the current price.
- **Project 2 uses 230 V mains, which can kill.** A qualified person should wire the bulb side.
- **In a real gas leak:** do not touch electrical switches or light a flame. Leave, and from outside call [1906, India's LPG leak helpline](https://india.gov.in/directory/helpline).

## Testing status

| Project | Status on Dec 3, 2026 |
| --- | --- |
| 1. Piezo charger | Circuit design only. Not tested on real hardware. |
| 2. Gas leakage | Code passed a syntax check only. Not tested on real hardware. Not a certified safety device. |
| 3. Smart irrigation | Code passed a syntax check and a simulation. Not tested on real hardware. |
| 4. Railway wagon | Code passed a syntax check with stand-in libraries and a simulation. Not compiled for the ESP32 or tested on real hardware. |
