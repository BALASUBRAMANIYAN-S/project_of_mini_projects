# Railway Wagon Load Monitoring and Alert System

Dec 3, 2026 · @BALA

## Introduction

While goods travel by train, they can leak out of a wagon, be stolen, or be loaded wrongly. Often nobody notices until the train reaches its destination.

This system watches the load weight all the time. If the weight **goes down** (leak or theft) or **goes up** (extra load), it sounds a buzzer, shows a warning on the LCD and sends the **GPS location** to your phone, so you know where it happened.

| Situation | Buzzer | LCD screen | Phone alert |
| --- | --- | --- | --- |
| Weight stays the same | OFF | Normal | No |
| Weight decreases | ON | WEIGHT LOSS | Yes, with location |
| Weight increases | ON | EXTRA WEIGHT | Yes, with location |

This document assumes three things:

- It is a **small working model**. A platform on a 5 kg or 20 kg load cell stands for the wagon. A real wagon needs industrial load cells rated in tonnes and approval from the railway.
- The GPS module only **finds** the location. To **send** it, the ESP32 uses Wi-Fi (a phone hotspot or pocket router) and the **Blynk IoT** app. No extra module is needed for the model.
- Power comes from a **USB power bank**.

## Block diagram

&#91;embedded content: Block diagram of the wagon load monitoring system\]

The load cell and HX711 measure the weight and the GPS gives the location. The ESP32 compares the weight, then warns you on the screen, with the buzzer and on your phone.

## Components

| Part | Qty | Job |
| --- | --- | --- |
| ESP32 development board | 1 | The brain. Reads the sensors, drives the screen and buzzer, connects to Wi-Fi |
| Load cell, bar type (5 kg or 20 kg) | 1 | Bends very slightly under weight and gives a tiny electrical signal |
| HX711 module | 1 | Makes that tiny signal bigger and turns it into numbers |
| LCD 16x2 with I2C backpack | 1 | Shows the weight and the alert, using only 4 wires |
| GPS module (NEO-6M) with antenna | 1 | Finds the location |
| Active buzzer, small, 3 to 5 V | 1 | Sounds the alarm |
| USB power bank (5 V) and cable | 1 | Power |
| Two flat plates (wood or acrylic), screws and spacers | 1 set | Base and platform for the load cell |
| Jumper wires and breadboard | as needed | Connections |
| I2C level shifter (recommended) | 1 | Protects the ESP32 from the 5 V signals of the LCD backpack |

The **BOOT** button already on the ESP32 board is used to zero the scale and lock the load, so no extra button is needed.

## Circuit diagram

&#91;embedded content: Circuit diagram of the wagon load monitoring system\]

A **dot** means two wires are joined. A **small arc** means they cross without touching.

| From | Connect to |
| --- | --- |
| USB power bank | ESP32 USB port |
| Load cell red, black, white, green | HX711 E+, E−, A−, A+ |
| HX711 VCC, GND | ESP32 3V3, GND |
| HX711 DT, SCK | GPIO32, GPIO33 |
| LCD VCC, GND | ESP32 VIN (5 V), GND |
| LCD SDA, SCL | GPIO21, GPIO22 |
| GPS VCC, GND | ESP32 VIN (5 V), GND |
| GPS TX, RX | GPIO16, GPIO17 |
| Buzzer +, − | GPIO25, GND |

- Load cell wire colours can differ between makers. Check the seller's sheet.
- Check the label on your GPS board before giving it 5 V. Most NEO-6M boards accept it.
- The LCD I2C board pulls SDA and SCL up to 5 V. Many hobby builds connect it directly, but to stay within the ESP32 rating, put an **I2C level shifter** on these two wires: low side to 3V3, GPIO21 and GPIO22, high side to 5 V and the LCD.

## How it works

1. **Zero:** with the platform empty, hold the BOOT button for 3 seconds. The screen now reads about 0 kg.
2. **Load:** place the goods on the platform.
3. **Lock:** press BOOT once, or turn on the **Lock load** switch in the phone app. The system saves this as the correct weight.
4. **Monitor:** the ESP32 compares the live weight with the locked weight all the time.
5. **Alert:** if the difference is more than the limit for 5 seconds, the buzzer beeps, the screen shows the warning and your phone gets the location.
6. **Back to normal:** if the weight returns for 5 seconds, the buzzer stops.

### Avoiding false alarms

A moving train shakes, so the weight reading jumps. The code handles this in three ways:

| Setting | Starting value | Purpose |
| --- | --- | --- |
| Smoothing | Middle value of the last 15 readings | Removes sudden spikes |
| Alert limit | 0.10 kg (100 g) | Ignores small noise |
| Confirm time | 5 seconds | Ignores short bumps |

Because the comparison is always with the **locked** weight, a slow leak adds up and is caught once the total loss passes the limit.

**Power cut:** the zero point and locked weight are saved in the ESP32 memory, so a restart does not forget them.

**No network:** the buzzer and screen still work. The latest alert is held, with its location, and sent when Wi-Fi returns, as long as the power stays on.

## GPS location

The GPS module **measures** the location from satellites. It does not guess or predict it.

- The NEO-6M is rated at about [2.5 m position accuracy](https://pmc.ncbi.nlm.nih.gov/articles/PMC8125624/table/sensors-21-03127-t002) (half of the readings fall within that distance) and about 27 seconds for a first fix, measured under set test conditions. Expect it to be slower and less exact in real use.
- It needs a view of the sky. Place the antenna on top, facing up. Tunnels, covered sheds and indoor rooms block it.
- The code accepts a position only when at least 4 satellites are used and the quality value (HDOP) is 2.5 or lower.
- If the signal is lost, it sends the **last good location** and says how old it is.

The phone alert carries a link like `https://maps.google.com/?q=LATITUDE,LONGITUDE`. Open it to see the point on Google Maps.

## Phone alert setup (Blynk IoT)

1. Log in at [blynk.cloud](https://blynk.cloud/), open **Developer Zone** and create a template named *Wagon Monitor* (hardware ESP32, connection Wi-Fi).
2. Add these **Virtual Pin** datastreams:

| Pin | Name | Type | App widget |
| --- | --- | --- | --- |
| V0 | Weight now (kg) | Double, 0 to 50 | Value display |
| V1 | Locked weight (kg) | Double, 0 to 50 | Value display |
| V2 | Status | String | Value display |
| V3 | Location link | String | Value display |
| V4 | Lock load | Integer, 0 to 1 | Switch |

3. In the [Events & Notifications](https://docs.blynk.io/en/getting-started/events-tutorial) tab, create an event with the code `weight_alert` and turn on its notifications.
4. [Create a device](https://docs.blynk.io/en/getting-started/activating-devices/manual-device-activation) from the template. Copy its **Template ID**, **Template Name** and **Auth Token** into the code.
5. In the **Blynk IoT** phone app, open the device and add the widgets from the table.

Blynk's [Map widget](https://docs.blynk.io/en/blynk.console/widgets-console/map) needs a paid plan, so this project sends a Google Maps link as text instead. Copy the link into your browser.

The free plan [limits](https://docs.blynk.io/en/blynk.console/limits) include 100,000 device messages a month and 100 events per device a day. While the weight is steady, the code sends readings only every 3 minutes. If a shaky ride sends too many messages, raise the `0.05` kg value in `sendToBlynk`.

## ESP32 code

In the Arduino IDE, install the **esp32** board package and these libraries: **Blynk**, **HX711** (by Bogdan Necula), **TinyGPSPlus** (by Mikal Hart) and **LiquidCrystal I2C**. Choose the board **ESP32 Dev Module**, change the lines marked 1, 2 and 3, then upload.

The code passed a syntax check with stand-in libraries and a simulation with fake weight and GPS values. It has **not** been compiled for the ESP32 or tested on real hardware.

```cpp
// Railway Wagon Load Monitoring and Alert System (ESP32 + Blynk)

// 1. Paste your own values from Blynk here
#define BLYNK_TEMPLATE_ID   "TMPLxxxxxxx"
#define BLYNK_TEMPLATE_NAME "Wagon Monitor"
#define BLYNK_AUTH_TOKEN    "YourAuthToken"
#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <LiquidCrystal_I2C.h>
#include <HX711.h>
#include <TinyGPSPlus.h>
#include <Preferences.h>
#include <algorithm>

// 2. Your hotspot (2.4 GHz)
const char WIFI_NAME[] = "YourHotspotName";
const char WIFI_PASS[] = "YourHotspotPassword";

// Pins
const int HX_DT      = 32;
const int HX_SCK     = 33;
const int GPS_RX     = 16;      // connect to GPS TX
const int GPS_TX     = 17;      // connect to GPS RX
const int BUZZER_PIN = 25;
const int BUTTON_PIN = 0;       // BOOT button on the board

// 3. Calibration: raw reading for 1 kg
float CAL_FACTOR = 420000.0;

const float ALERT_KG = 0.10;                 // allowed change
const unsigned long CONFIRM_MS = 5000;       // must last this long
const int WINDOW = 15;                       // readings used for smoothing

LiquidCrystal_I2C lcd(0x27, 16, 2);          // try 0x3F if blank
HX711 scale;
TinyGPSPlus gps;
HardwareSerial gpsSerial(2);
Preferences memory;
BlynkTimer timer;

enum LoadState { NORMAL, LOSS, EXTRA };
LoadState state = NORMAL;
LoadState candidate = NORMAL;
unsigned long candidateSince = 0;

float samples[WINDOW];
int sampleCount = 0;
int sampleIndex = 0;
float weight = 0;
float lockedWeight = 0;
bool armed = false;

bool haveFix = false;
double lastLat = 0, lastLon = 0;
unsigned long lastFixAt = 0;

bool alertWaiting = false;
char alertText[200];
unsigned long alertAt = 0;

bool sendNow = true;
float sentWeight = 0;
unsigned long lastSend = 0;

const char *statusText() {
  if (!armed) return "NOT LOCKED";
  if (state == LOSS) return "WEIGHT LOSS";
  if (state == EXTRA) return "EXTRA WEIGHT";
  return "NORMAL";
}

void locationText(char *out, size_t size) {
  if (!haveFix) {
    snprintf(out, size, "GPS not fixed yet");
    return;
  }
  unsigned long age = (millis() - lastFixAt) / 1000;
  if (age <= 10)
    snprintf(out, size, "https://maps.google.com/?q=%.6f,%.6f", lastLat, lastLon);
  else
    snprintf(out, size, "https://maps.google.com/?q=%.6f,%.6f (%lu s old)",
             lastLat, lastLon, age);
}

void readGPS() {
  while (gpsSerial.available()) gps.encode(gpsSerial.read());

  if (gps.location.isValid() && gps.location.isUpdated() &&
      gps.satellites.value() >= 4 &&
      gps.hdop.isValid() && gps.hdop.hdop() <= 2.5) {
    lastLat = gps.location.lat();
    lastLon = gps.location.lng();
    lastFixAt = millis();
    haveFix = true;
  }
}

void clearSamples() {
  sampleCount = 0;
  sampleIndex = 0;
}

void readLoadCell() {
  if (!scale.is_ready()) return;
  samples[sampleIndex] = scale.get_units(1);
  sampleIndex = (sampleIndex + 1) % WINDOW;
  if (sampleCount < WINDOW) sampleCount++;

  float sorted[WINDOW];
  for (int i = 0; i < sampleCount; i++) sorted[i] = samples[i];
  std::sort(sorted, sorted + sampleCount);
  weight = sorted[sampleCount / 2];          // middle value
}

void saveLock() {
  memory.putBool("armed", armed);
  memory.putFloat("locked", lockedWeight);
}

void lockLoad() {
  if (sampleCount < WINDOW) return;          // wait for steady readings
  lockedWeight = weight;
  armed = true;
  state = candidate = NORMAL;
  saveLock();
  sendNow = true;
}

void unlockLoad() {
  armed = false;
  state = candidate = NORMAL;
  alertWaiting = false;
  saveLock();
  sendNow = true;
}

void zeroScale() {              // platform must be empty
  scale.tare(20);
  memory.putLong("zero", scale.get_offset());
  clearSamples();
  weight = 0;
  unlockLoad();
}

void checkButton() {
  static unsigned long pressedAt = 0;
  static bool zeroDone = false;
  bool pressed = digitalRead(BUTTON_PIN) == LOW;

  if (pressed) {
    if (pressedAt == 0) {
      pressedAt = millis();
      zeroDone = false;
    } else if (!zeroDone && millis() - pressedAt >= 3000) {
      zeroScale();              // long press
      zeroDone = true;
    }
  } else if (pressedAt != 0) {
    if (!zeroDone && millis() - pressedAt >= 50) {
      if (armed) unlockLoad();  // short press
      else lockLoad();
    }
    pressedAt = 0;
  }
}

void checkWeight() {
  if (!armed || sampleCount < WINDOW) return;

  float diff = weight - lockedWeight;
  float limit = (state == NORMAL) ? ALERT_KG : ALERT_KG * 0.7;
  LoadState seen = NORMAL;
  if (diff < -limit) seen = LOSS;
  else if (diff > limit) seen = EXTRA;

  if (seen != candidate) {
    candidate = seen;
    candidateSince = millis();
  }
  if (candidate == state || millis() - candidateSince < CONFIRM_MS) return;

  state = candidate;            // change confirmed
  sendNow = true;

  if (state != NORMAL) {
    char place[100];
    locationText(place, sizeof(place));
    snprintf(alertText, sizeof(alertText), "%s %.2f kg. %s",
             statusText(), diff < 0 ? -diff : diff, place);
    alertWaiting = true;
    alertAt = millis();
  }
}

void sendToBlynk() {
  if (!Blynk.connected()) return;

  if (alertWaiting) {
    char message[240];
    unsigned long late = (millis() - alertAt) / 60000;
    if (late >= 1)
      snprintf(message, sizeof(message), "%s (%lu min ago)", alertText, late);
    else
      snprintf(message, sizeof(message), "%s", alertText);
    Blynk.logEvent("weight_alert", message);
    alertWaiting = false;
  }

  unsigned long now = millis();
  unsigned long gap = (state == NORMAL) ? 180000 : 30000;
  float moved = weight - sentWeight;
  bool changed = (moved > 0.05 || moved < -0.05) && now - lastSend >= 10000;

  if (sendNow || changed || now - lastSend >= gap) {
    char place[100];
    locationText(place, sizeof(place));
    Blynk.virtualWrite(V0, weight);
    Blynk.virtualWrite(V3, place);
    if (sendNow) {
      Blynk.virtualWrite(V1, armed ? lockedWeight : 0);
      Blynk.virtualWrite(V2, statusText());
      Blynk.virtualWrite(V4, armed ? 1 : 0);
    }
    sentWeight = weight;
    lastSend = now;
    sendNow = false;
  }
}

void showLines(const char *top, const char *bottom) {
  char line[17];
  snprintf(line, sizeof(line), "%-16s", top);
  lcd.setCursor(0, 0);
  lcd.print(line);
  snprintf(line, sizeof(line), "%-16s", bottom);
  lcd.setCursor(0, 1);
  lcd.print(line);
}

void updateScreen() {
  char top[24], bottom[24];
  snprintf(top, sizeof(top), "W:%6.2fkg GPS:%c", weight, haveFix ? 'Y' : 'N');
  if (!armed) snprintf(bottom, sizeof(bottom), "NOT LOCKED");
  else if (state == LOSS) snprintf(bottom, sizeof(bottom), "WEIGHT LOSS!");
  else if (state == EXTRA) snprintf(bottom, sizeof(bottom), "EXTRA WEIGHT!");
  else snprintf(bottom, sizeof(bottom), "OK LOCK:%6.2f", lockedWeight);
  showLines(top, bottom);

  Serial.print("Weight: ");   Serial.print(weight);
  Serial.print("  Status: "); Serial.print(statusText());
  Serial.print("  Satellites: "); Serial.println(gps.satellites.value());
}

void beepBuzzer() {
  static bool on = false;
  on = (state != NORMAL) && !on;
  digitalWrite(BUZZER_PIN, on ? HIGH : LOW);
}

BLYNK_CONNECTED() {
  sendNow = true;               // show the real state in the app
}

BLYNK_WRITE(V4) {               // Lock load switch in the app
  if (param.asInt() == 1) lockLoad();
  else unlockLoad();
  sendNow = true;
}

void setup() {
  Serial.begin(115200);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  lcd.init();
  lcd.backlight();
  showLines("Wagon Monitor", "Starting...");

  gpsSerial.setRxBufferSize(1024);
  gpsSerial.begin(9600, SERIAL_8N1, GPS_RX, GPS_TX);

  scale.begin(HX_DT, HX_SCK);
  while (!scale.wait_ready_timeout(1000)) {
    showLines("Check HX711", "wiring");
  }
  scale.set_scale(CAL_FACTOR);

  memory.begin("wagon", false);
  if (memory.isKey("zero")) {
    scale.set_offset(memory.getLong("zero"));    // keep old zero
  } else {
    scale.tare(20);                              // first start: empty
    memory.putLong("zero", scale.get_offset());
  }
  armed = memory.getBool("armed", false);
  lockedWeight = memory.getFloat("locked", 0);

  WiFi.begin(WIFI_NAME, WIFI_PASS);
  Blynk.config(BLYNK_AUTH_TOKEN);

  timer.setInterval(500L, updateScreen);
  timer.setInterval(300L, beepBuzzer);
  timer.setInterval(1000L, sendToBlynk);
}

void loop() {
  readGPS();
  readLoadCell();
  checkButton();
  checkWeight();
  if (WiFi.status() == WL_CONNECTED) Blynk.run();
  timer.run();
}
```

## Setup and testing

### Build the platform

Screw one end of the load cell to the base plate and the other end to the top plate, with a small spacer at each end. Point the arrow on the load cell **downward**. Nothing else should touch the top plate.

### Calibrate

1. Set `CAL_FACTOR = 1.0`, upload and open the Serial Monitor at **115200**.
2. With the platform empty, hold BOOT for 3 seconds.
3. Place a known weight, for example a 1 kg packet. Note the **Weight** number shown.
4. Divide that number by the known weight in kg. Put the result in `CAL_FACTOR` and upload again.
5. Empty the platform and hold BOOT for 3 seconds. The 1 kg packet should now read about 1.00.

### Tests

First go outdoors or near a window until the screen shows **GPS:Y**. Then lock a 2 kg load.

| Test | Expected result |
| --- | --- |
| Leave the load still | No buzzer |
| Tap the platform quickly | No buzzer |
| Remove 0.5 kg for more than 5 seconds | WEIGHT LOSS, buzzer, phone alert with link |
| Put it back | Buzzer stops after about 5 seconds |
| Add 0.5 kg | EXTRA WEIGHT, buzzer, phone alert |
| Turn hotspot off, remove weight, turn it on | Alert arrives late |
| Unplug and plug in again | Locked weight is remembered |

### Common problems

| Problem | What to check |
| --- | --- |
| Weight goes negative when you add load | Swap the A+ and A− wires |
| Reading jumps or drifts | Loose screws or wires, plate touching something, strong sun or wind |
| Screen blank or only boxes | Turn the blue contrast screw. Try address `0x3F` |
| Screen says *Check HX711* | DT on GPIO32, SCK on GPIO33, VCC and GND |
| GPS:N stays | Go outdoors and wait a few minutes. GPS TX must go to GPIO16 |
| Device offline in Blynk | Hotspot name and password, 2.4 GHz, Template ID and token |

## Limits and future improvements

**Limits of this model**

- It handles only a few kilograms. It cannot be fitted to a real wagon as it is.
- It needs a Wi-Fi hotspot travelling with it. Without one, phone alerts wait.
- Temperature changes and strong shaking can move the reading, so a real system needs field testing.
- GPS does not work well in tunnels or covered places.

**Future improvements**

- Industrial load cells at several points under the wagon, with their readings added together
- A 4G (LTE) module with a SIM card, so no hotspot is needed
- SMS alert to the station master or goods owner
- A rechargeable battery with solar charging and a weatherproof box
- A door sensor to detect opening
- A web page that shows the route and alert points on a map
