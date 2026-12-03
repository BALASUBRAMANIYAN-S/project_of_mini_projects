# IoT-Based Smart Irrigation System

Dec 3, 2026 · @BALA

## Introduction

This system waters plants by itself. A sensor checks how wet the soil is. When the soil is dry, the ESP32 switches the water pump **ON**. When the soil is wet, it switches the pump **OFF**.

You can also see the readings on your phone and control the pump with the **Blynk IoT** app. An ultrasonic sensor watches the water tank, and a buzzer warns you when the water is low.

| Situation | Water pump | Buzzer |
| --- | --- | --- |
| Soil is dry, tank has water | ON | OFF |
| Soil is wet | OFF | OFF |
| Tank water is low | OFF (to protect the pump) | ON |

This document assumes three things. Change them if your project is different:

- The **ultrasonic sensor** measures the water level in the tank.
- The batteries are **two rechargeable 3.7 V lithium-ion cells (18650)**. A 3 V coin cell is too weak to run a pump.
- The value sent to Blynk is **soil moisture**. Air humidity would need an extra sensor such as the DHT11.

## Block diagram

&#91;embedded content: Block diagram of the smart irrigation system\]

The sensors tell the ESP32 what is happening. The ESP32 then switches the buzzer and the pump, and shares the readings with your phone through Blynk.

## Components

| Part | Qty | Job |
| --- | --- | --- |
| ESP32 development board | 1 | The brain. Reads the sensors, switches the pump and connects to Wi-Fi |
| Soil moisture sensor (capacitive type is best) | 1 | Measures how wet the soil is |
| Ultrasonic sensor HC-SR04 | 1 | Measures the distance down to the water in the tank |
| Relay module, 1 channel, 5 V, works with a 3.3 V signal (high-level trigger) | 1 | An electronic switch for the pump |
| Mini DC water pump (3 to 6 V) with pipe | 1 | Pushes water to the plants |
| Active buzzer, small, 3 to 5 V | 1 | Beeps when tank water is low |
| 18650 lithium-ion cell, 3.7 V | 2 | Power source, joined in series (about 7.4 V) |
| 2-cell holder, 2S BMS board and 8.4 V 2S charger | 1 each | Hold, protect and charge the cells |
| Buck converter (LM2596 or MP1584) | 1 | Lowers the battery voltage to a steady 5 V |
| Diode 1N4007 | 1 | Protects the circuit from voltage spikes made by the pump |
| Resistors: 1 kΩ and 2 kΩ | 1 each | Lower the ultrasonic ECHO signal to a safe level for the ESP32 |
| On/off switch, jumper wires, breadboard | as needed | Connections |
| Capacitor 470 to 1000 µF, 16 V (optional) | 1 | Stops the ESP32 restarting when the pump starts |

## Power and safety

Power flows in this order:

**2 cells (7.4 V) → BMS → switch → buck converter → 5 V → ESP32, sensors, relay and pump**

A full pair of cells gives about 8.4 V, which is too high for the pump and the sensors. The buck converter lowers it to 5 V.

### Set the buck converter first

1. Connect **only the battery** to IN+ and IN−.
2. Put a multimeter on OUT+ and OUT−.
3. Turn the small screw slowly until the meter shows **5.0 V**.
4. Switch off, then connect the ESP32 and the other parts.

### Safety rules

- Use a **2S BMS** and a **2S (8.4 V) charger**. A single-cell TP4056 board cannot charge two cells in series.
- Never charge non-rechargeable lithium cells.
- Check + and − before switching on, and never let the battery wires touch each other.
- Keep the ESP32, relay, battery and buck converter in a dry box. Only the pump and the soil probe go near water.
- Do not let the pump run dry. It can burn out.
- Fit the 1N4007 diode across the pump, with the **silver band on the pump + side**.
- Join all the ground (−) wires together.

## Circuit diagram

&#91;embedded content: Circuit diagram of the smart irrigation system\]

A **dot** means two wires are joined. A **small arc** means they cross without touching.

**When the USB cable is plugged in** (to upload code or use the Serial Monitor), disconnect the wire on ESP32 **VIN**. The battery can still power the other parts, as all grounds stay joined.

| From | Connect to |
| --- | --- |
| Battery + (through the switch) | Buck IN+ |
| Battery − | Buck IN− |
| Buck OUT+ (5.0 V) | ESP32 VIN, HC-SR04 VCC, Relay VCC, Relay COM |
| Buck OUT− | GND of every part |
| Soil sensor VCC, AO, GND | ESP32 3V3, GPIO34, GND |
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 ECHO | Through 1 kΩ to GPIO33. Add 2 kΩ from GPIO33 to GND |
| HC-SR04 GND | GND |
| Relay IN, GND | GPIO26, GND |
| Relay NO | Pump + |
| Pump − | GND |
| 1N4007 diode | Across the pump, silver band to pump + |
| Buzzer +, − | GPIO27, GND |
| Optional capacitor | Across buck OUT+ and OUT−, + leg to OUT+ |

## How it works

Every 2 seconds the ESP32 repeats these steps:

1. It reads the soil sensor and turns the reading into **0% (dry) to 100% (wet)**.
2. It reads the distance from the ultrasonic sensor to the water surface.
3. **Tank check first:** if the water is too low, the pump stays OFF and the buzzer beeps.
4. If the water is fine, the ESP32 decides about the pump using the mode below.
5. It sends the readings to the Blynk app.

| Mode | Who controls the pump | Rule |
| --- | --- | --- |
| Auto | The soil sensor | ON below 35% moisture, OFF above 60% |
| Manual | You, from the phone | The Blynk switch turns the pump ON or OFF |

**Why two limits?** With only one limit, the pump would keep clicking ON and OFF when the soil is close to it. The gap between 35% and 60% stops that.

**Water level:** the ultrasonic sensor sits at the top of the tank and looks down. A **larger** distance means **less** water. In the code, more than 15 cm (or no echo at all) counts as low. Change this number to fit your tank.

**Without internet**, auto mode and the buzzer keep working. Only the phone control stops until Wi-Fi returns.

## Blynk IoT setup

Blynk is the phone app and website that shows your readings and sends your button presses to the ESP32.

1. Create a free account at [blynk.cloud](https://blynk.cloud/).
2. Open **Developer Zone** and create a new template named *Smart Irrigation* (hardware ESP32, connection Wi-Fi).
3. In the template, open **Datastreams** and add four **Virtual Pin** datastreams:

| Pin | Name | Type and range | App widget |
| --- | --- | --- | --- |
| V0 | Soil moisture | Integer, 0 to 100 (%) | Gauge |
| V1 | Pump | Integer, 0 to 1 | Switch |
| V2 | Auto mode | Integer, 0 to 1 | Switch |
| V3 | Water distance | Integer, 0 to 400 (cm) | Value display |

4. Open the [Events & Notifications](https://docs.blynk.io/en/getting-started/events-tutorial) tab, create three events with exactly these codes, and turn on notifications for each:

| Event code | Phone message |
| --- | --- |
| `soil_dry` | Soil is dry, pump started |
| `soil_wet` | Soil is wet, pump stopped |
| `low_water` | Water tank is low |

5. [Create a device](https://docs.blynk.io/en/getting-started/activating-devices/manual-device-activation): **Devices > Create New Device**, then choose your template.
6. Copy the **Template ID**, **Template Name** and **Auth Token** into the code. You can find the ID and token under **Devices > your device > Developer Tools**. Keep the token private.
7. Install the **Blynk IoT** app, log in, open your device, add the widgets from the first table and link each one to its pin.
8. In the app, switch **Auto mode ON** to let the sensor control the pump. Switch it OFF to control the pump yourself.

**Free plan limits:** Blynk's [limits page](https://docs.blynk.io/en/blynk.console/limits) lists 100,000 device messages per month, 50 datastreams and 5 events per template, and 100 events per device per day. This project uses 4 datastreams and 3 events, and the code sends readings only when they change.

## ESP32 code

In the Arduino IDE, install the **esp32** board package (by Espressif) and the **Blynk** library. Choose the board **ESP32 Dev Module**. Change the lines marked 1, 2 and 3, then upload.

The code passed a syntax check and a simulation with fake sensor values. It has **not** been tested on real hardware.

```cpp
// IoT-Based Smart Irrigation System (ESP32 + Blynk)

// 1. Paste your own values from Blynk here
#define BLYNK_TEMPLATE_ID   "TMPLxxxxxxx"
#define BLYNK_TEMPLATE_NAME "Smart Irrigation"
#define BLYNK_AUTH_TOKEN    "YourAuthToken"
#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>

// 2. Your Wi-Fi (2.4 GHz)
const char WIFI_NAME[] = "YourWiFiName";
const char WIFI_PASS[] = "YourWiFiPassword";

// Pins
const int SOIL_PIN   = 34;
const int TRIG_PIN   = 25;
const int ECHO_PIN   = 33;
const int RELAY_PIN  = 26;
const int BUZZER_PIN = 27;

// For a HIGH-level trigger relay. If the pump works backwards, swap these.
const int RELAY_ON  = HIGH;
const int RELAY_OFF = LOW;

// 3. Soil calibration: check "Soil raw" in the Serial Monitor
const int DRY_VALUE = 3000;   // reading in dry air
const int WET_VALUE = 1300;   // reading in water

const int PUMP_ON_BELOW  = 35;   // % moisture
const int PUMP_OFF_ABOVE = 60;   // % moisture
const int TANK_LOW_CM    = 15;   // farther than this = low water

BlynkTimer timer;

bool autoMode    = true;
bool manualPump  = false;
bool pumpOn      = false;
bool tankLow     = false;
bool lowReported = false;

int moisture     = 0;
int distanceCm   = 0;
int appPump      = -1;     // what the app switch shows now
int sentMoisture = -100;
int sentDistance = -100;
unsigned long lastSend = 0;

int readMoisture() {
  long total = 0;
  for (int i = 0; i < 10; i++) {
    total += analogRead(SOIL_PIN);
    delay(5);
  }
  int raw = total / 10;
  Serial.print("Soil raw: ");
  Serial.print(raw);
  int percent = map(raw, DRY_VALUE, WET_VALUE, 0, 100);
  return constrain(percent, 0, 100);
}

int readEcho() {             // distance in cm, 0 = no echo
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  unsigned long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  return duration / 58;
}

int readDistance() {         // middle value of 3 readings
  int a = readEcho(); delay(30);
  int b = readEcho(); delay(30);
  int c = readEcho();
  return max(min(a, b), min(max(a, b), c));
}

void setPump(bool on) {
  pumpOn = on;
  digitalWrite(RELAY_PIN, on ? RELAY_ON : RELAY_OFF);
}

void sendEvent(const char *code) {
  if (Blynk.connected()) Blynk.logEvent(code);
}

void sendToBlynk() {
  if (!Blynk.connected()) return;

  if (appPump != (pumpOn ? 1 : 0)) {
    appPump = pumpOn ? 1 : 0;
    Blynk.virtualWrite(V1, appPump);
  }

  // Send readings only when they change (saves free-plan messages)
  unsigned long now = millis();
  bool changed = abs(moisture - sentMoisture) >= 3 ||
                 abs(distanceCm - sentDistance) >= 2;
  if ((changed && now - lastSend >= 10000) || now - lastSend >= 600000) {
    Blynk.virtualWrite(V0, moisture);
    Blynk.virtualWrite(V3, distanceCm);
    sentMoisture = moisture;
    sentDistance = distanceCm;
    lastSend = now;
  }
}

void updateSystem() {
  moisture   = readMoisture();
  distanceCm = readDistance();

  // Tank check (2 cm gap stops flickering)
  if (distanceCm == 0 || distanceCm > TANK_LOW_CM) tankLow = true;
  else if (distanceCm <= TANK_LOW_CM - 2)          tankLow = false;

  if (!tankLow) {
    lowReported = false;
  } else if (!lowReported && Blynk.connected()) {
    Blynk.logEvent("low_water");
    lowReported = true;
  }

  // Phone not connected: never leave a manual pump running
  if (!Blynk.connected()) manualPump = false;

  if (tankLow) {
    manualPump = false;
    setPump(false);
  } else if (autoMode) {
    if (!pumpOn && moisture < PUMP_ON_BELOW) {
      setPump(true);
      sendEvent("soil_dry");
    } else if (pumpOn && moisture > PUMP_OFF_ABOVE) {
      setPump(false);
      sendEvent("soil_wet");
    }
  } else {
    setPump(manualPump);
  }

  Serial.print("  Moisture %: "); Serial.print(moisture);
  Serial.print("  Water cm: ");   Serial.print(distanceCm);
  Serial.print("  Pump: ");       Serial.println(pumpOn ? "ON" : "OFF");

  sendToBlynk();
}

void beepBuzzer() {          // beep while the tank is low
  static bool state = false;
  state = tankLow && !state;
  digitalWrite(BUZZER_PIN, state ? HIGH : LOW);
}

BLYNK_CONNECTED() {          // show the real state in the app
  Blynk.virtualWrite(V2, autoMode ? 1 : 0);
  appPump = -1;
}

BLYNK_WRITE(V1) {            // pump switch in the app
  appPump = param.asInt();
  if (!autoMode) manualPump = (appPump == 1);
  updateSystem();
}

BLYNK_WRITE(V2) {            // auto mode switch in the app
  autoMode = (param.asInt() == 1);
  if (!autoMode) manualPump = pumpOn;
  updateSystem();
}

void setup() {
  Serial.begin(115200);
  pinMode(RELAY_PIN, OUTPUT);
  setPump(false);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // These do not block, so watering works even without internet
  WiFi.begin(WIFI_NAME, WIFI_PASS);
  Blynk.config(BLYNK_AUTH_TOKEN);

  timer.setInterval(2000L, updateSystem);
  timer.setInterval(500L, beepBuzzer);
}

void loop() {
  if (WiFi.status() == WL_CONNECTED) Blynk.run();
  timer.run();
}
```

## Build and test

1. Set the buck converter to 5.0 V.
2. Wire the sensors and buzzer. Upload the code and open the Serial Monitor at **115200**.
3. Note **Soil raw** with the probe in dry air, then in water (only up to the marked line). Put these numbers in `DRY_VALUE` and `WET_VALUE`, and upload again.
4. Mount the ultrasonic sensor on top of the tank, at least 3 cm above a full tank. Set `TANK_LOW_CM` to the distance you read when the water is low.
5. Connect the relay and pump, and put the pump under water.
6. Run the tests below.

| Test | Expected result |
| --- | --- |
| Probe in dry soil, tank full | Pump ON, `soil_dry` alert |
| Probe in wet soil | Pump OFF, `soil_wet` alert |
| Tank nearly empty | Pump OFF, buzzer beeps, `low_water` alert |
| Auto mode OFF, press Pump switch | Pump follows your switch |
| Wi-Fi turned off, dry soil | Pump still works in auto mode |

### Common problems

| Problem | What to check |
| --- | --- |
| Pump works backwards | Swap `RELAY_ON` and `RELAY_OFF`, or set the relay jumper to high trigger |
| ESP32 restarts when the pump starts | Add the capacitor on the 5 V output, check the diode and charge the cells |
| Device stays offline in Blynk | Check Wi-Fi name, password, 2.4 GHz network, Template ID and token |
| Buzzer always beeps | Ultrasonic wiring, ECHO resistors and the `TANK_LOW_CM` value |
| Moisture always 0% or 100% | Redo step 3; check the sensor AO wire is on GPIO34 |
| Compile error about Blynk | The three `#define` lines must be above `#include <BlynkSimpleEsp32.h>` |
