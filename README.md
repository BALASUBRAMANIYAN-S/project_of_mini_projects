# Mini Projects: Electronics and IoT

Dec 3, 2026 · @BALA

This folder has four beginner mini projects. Each project folder has its own README, a PDF document and diagram images. This page is the short summary of all four. For full wiring tables, code and testing steps, open the project README.

## Project list

| No. | Project | Controller | What it does | Documents |
| --- | --- | --- | --- | --- |
| 1 | [Piezoelectric Phone Charger](#1-piezoelectric-energy-harvesting-phone-charger) | None | Turns pressure on piezo discs into stored electricity | [README](Footstep_power/README.md) · [PDF](Footstep_power/Footstep_power.pdf) |
| 2 | [Gas Leakage Detection](#2-iot-based-smart-gas-leakage-detection-and-safety-system) | Arduino Uno | Sounds a buzzer and switches off a bulb when gas leaks | [README](Gas_Leakage/README.md) · [PDF](Gas_Leakage/Gas_Leakage.pdf) |
| 3 | [Smart Irrigation](#3-iot-based-smart-irrigation-system) | ESP32 | Waters plants automatically, with phone control | [README](IoT-Based%20Smart%20Irrigation%20System/README.md) · [PDF](IoT-Based%20Smart%20Irrigation%20System/IoT-Based%20Smart%20Irrigation%20System.pdf) |
| 4 | [Railway Wagon Load Monitoring](#4-railway-wagon-load-monitoring-and-alert-system) | ESP32 | Detects a change in load weight and sends the GPS location | [README](Railway%20Wagon%20Load%20Monitoring%20and%20Alert%20System/README.md) · [PDF](Railway%20Wagon%20Load%20Monitoring%20and%20Alert%20System/Railway%20Wagon%20Load%20Monitoring%20and%20Alert%20System.pdf) |

---

## 1. Piezoelectric Energy Harvesting Phone Charger

**Aim:** To show how pressure on a piezoelectric disc can be changed into stored electrical energy.

**Main parts:** Piezo discs (27 or 35 mm), 1N4007 diodes (4 per bridge), 1000 µF 25 V capacitor, 24 V 1 W zener diode, MP1584 buck module, TP4056 charger module with protection, 18650 cell with holder, MT3608 boost module, USB female socket.

**Flow:** Piezo disc → Bridge rectifier → Capacitor and zener → Buck (5 V) → TP4056 → 18650 battery → Boost (5 V) → Phone

**How it works**

1. Pressing and releasing the disc makes an AC voltage.
2. The full-wave bridge rectifier changes AC into DC.
3. The buck converter lowers the voltage to 5 V.
4. The charger module stores the energy in the battery and protects it.
5. The boost converter raises the battery voltage to 5 V for the phone.

**Limit:** This is a concept demo. Piezo discs give too little power to really charge a phone. To show phone charging, charge the 18650 cell over USB first.

**Circuit diagram** (clearer copy: [schematic PDF](Footstep_power/Piezo%20Charger%20Schematic.pdf); block diagram: inside the [project PDF](Footstep_power/Footstep_power.pdf))

![Piezo charger circuit diagram](Footstep_power/footstep.png)

---

## 2. IoT-Based Smart Gas Leakage Detection and Safety System

**Aim:** To detect leaking gas early, sound an alarm and cut the power to a bulb.

**Main parts:** Arduino Uno, MQ-2 gas sensor module, active buzzer (5 V), 1-channel relay module (5 V), AC bulb with holder, 1 A fuse with holder, closed plastic box, breadboard, jumper wires, USB cable.

**Main pins:** MQ-2 AO → A0, Relay IN → D7, Buzzer + → D8

**How it works**

| State | Buzzer | Bulb |
| --- | --- | --- |
| Warm-up (first 2 minutes) | Off | Off |
| Safe | Off | On |
| Gas leak (reading 400 or more) | On | Off |

The alarm stops when the reading falls below 350. Change these two numbers to suit your sensor.

**IoT note:** The main parts have no Wi-Fi. For phone alerts you must add a NodeMCU (ESP8266) board. The NodeMCU program is not included.

**Block diagram**

![Gas leakage block diagram](Gas_Leakage/Gas_Leakage2.jpg)

**Circuit diagram**

![Gas leakage circuit diagram](Gas_Leakage/Gas_Leakage1.jpg)

---

## 3. IoT-Based Smart Irrigation System

**Aim:** To water plants automatically and to control the pump from a phone.

**Main parts:** ESP32, capacitive soil moisture sensor, HC-SR04 ultrasonic sensor, 5 V relay module (high-level trigger, works with 3.3 V signal), mini DC water pump (3 to 6 V), active buzzer, two 18650 cells with 2S BMS and 8.4 V charger, buck converter (set to 5.0 V), 1N4007 diode, 1 kΩ and 2 kΩ resistors, on/off switch.

**Main pins:** Soil AO → GPIO34, TRIG → GPIO25, ECHO → GPIO33 (through 1 kΩ, with 2 kΩ from GPIO33 to GND), Relay IN → GPIO26, Buzzer + → GPIO27

**How it works (auto mode)**

| Situation | Pump | Buzzer |
| --- | --- | --- |
| Soil dry (below 35%) and tank has water | On | Off |
| Soil wet (above 60%) | Off | Off |
| Tank water low | Off | On |

The **Blynk IoT** app shows the soil moisture and water level. You can also switch to manual mode and control the pump yourself.

**Assumptions:** The ultrasonic sensor measures the tank water level. Two 3.7 V 18650 cells are used, because 3 V coin cells are too weak for a pump. The "humidity" value is soil moisture.

**Block diagram**

![Smart irrigation block diagram](IoT-Based%20Smart%20Irrigation%20System/IoT-Based_Irrigation.png)

**Circuit diagram**

![Smart irrigation circuit diagram](IoT-Based%20Smart%20Irrigation%20System/IoT-Based_Irrigation1.jpg)

---

## 4. Railway Wagon Load Monitoring and Alert System

**Aim:** To notice when the load weight goes down (leak or theft) or up (extra load) during transport, and to report the location.

**Main parts:** ESP32, load cell (5 kg or 20 kg), HX711 module, LCD 16x2 with I2C backpack, NEO-6M GPS module with antenna, active buzzer, USB power bank, two flat plates with screws and spacers, I2C level shifter (recommended).

**Main pins:** HX711 DT → GPIO32, SCK → GPIO33, LCD SDA → GPIO21, SCL → GPIO22, GPS TX → GPIO16, GPS RX → GPIO17, Buzzer + → GPIO25

**How it works**

1. With the platform empty, hold the BOOT button for 3 seconds to set zero.
2. Place the goods and press BOOT once to lock the correct weight.
3. If the weight changes by more than 0.10 kg for 5 seconds, the buzzer sounds, the LCD shows a warning and the phone gets an alert with a Google Maps link.
4. Without network, the buzzer and LCD still work. The alert is sent when Wi-Fi returns, if the power stayed on.

**Limits:** This is a small model, not for a real railway wagon. It needs a Wi-Fi hotspot to send alerts. GPS measures the location, and it works poorly in tunnels and covered places.

**Block diagram**

![Wagon monitoring block diagram](Railway%20Wagon%20Load%20Monitoring%20and%20Alert%20System/Railway_Wagon.jpg)

**Circuit diagram**

![Wagon monitoring circuit diagram](Railway%20Wagon%20Load%20Monitoring%20and%20Alert%20System/Railway_Wagon1.jpg)

---

## Software setup

| Project | Board in Arduino IDE | Libraries | Phone app | Serial Monitor speed |
| --- | --- | --- | --- | --- |
| 1. Piezo charger | No code | None | None | None |
| 2. Gas leakage | Arduino Uno | None | None | 9600 |
| 3. Smart irrigation | ESP32 Dev Module | Blynk | Blynk IoT | 115200 |
| 4. Railway wagon | ESP32 Dev Module | Blynk, HX711 (Bogdan Necula), TinyGPSPlus (Mikal Hart), LiquidCrystal I2C | Blynk IoT | 115200 |

**Steps to upload code (projects 2, 3 and 4)**

1. Install the Arduino IDE.
2. For projects 3 and 4, install the **esp32** board package by Espressif.
3. Install the libraries from the table.
4. Copy the code from the project README into a new sketch.
5. For projects 3 and 4, enter your Blynk Template ID, Template Name, Auth Token, Wi-Fi name and password.
6. Select the board and port, then click **Upload**.

Keep your Blynk token and Wi-Fi password private. Remove them before you share the code or upload it to GitHub.

## Safety rules for all projects

- Remove the power before you change any wire.
- Check + and − before you switch on.
- Set buck and boost converters with a multimeter **before** you connect other parts.
- Lithium cells need the correct charger and protection board. Never short the battery wires. Two cells in series (project 3) need a 2S BMS and an 8.4 V charger.
- Keep electronics dry. In project 3, only the pump and soil probe go near water.
- **Project 2 uses 230 V mains, which can kill.** A qualified person should wire the bulb side.
- **In a real gas leak:** do not touch electrical switches or light a flame. Close the gas valve if safe, open doors and windows, leave, and from outside call [1906, India's LPG leak helpline](https://india.gov.in/directory/helpline).

## Testing status

| Project | Status on Dec 3, 2026 |
| --- | --- |
| 1. Piezo charger | Circuit design only. Not tested on real hardware. |
| 2. Gas leakage | Code passed a syntax check only. Not tested on real hardware. Not a certified safety device. |
| 3. Smart irrigation | Code passed a syntax check and a simulation. Not tested on real hardware. |
| 4. Railway wagon | Code passed a syntax check with stand-in libraries and a simulation. Not compiled for the ESP32 or tested on real hardware. |

## Folder structure

```
miniprojects/
├── README.md                                  (this file)
├── Footstep_power/                            (project 1)
│   ├── README.md
│   ├── Footstep_power.pdf
│   ├── Piezo Charger Schematic.pdf
│   └── footstep.png                           (circuit diagram)
├── Gas_Leakage/                               (project 2)
│   ├── README.md
│   ├── Gas_Leakage.pdf
│   ├── Gas_Leakage1.jpg                       (circuit diagram)
│   └── Gas_Leakage2.jpg                       (block diagram)
├── IoT-Based Smart Irrigation System/         (project 3)
│   ├── README.md
│   ├── IoT-Based Smart Irrigation System.pdf
│   ├── IoT-Based_Irrigation.png               (block diagram)
│   └── IoT-Based_Irrigation1.jpg              (circuit diagram)
└── Railway Wagon Load Monitoring and Alert System/   (project 4)
    ├── README.md
    ├── Railway Wagon Load Monitoring and Alert System.pdf
    ├── Railway_Wagon.jpg                      (block diagram)
    └── Railway_Wagon1.jpg                     (circuit diagram)
```
