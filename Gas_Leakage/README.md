# IoT-Based Smart Gas Leakage Detection and Safety System

Dec 3, 2026 · @BALA

## Introduction

This system detects leaking gas, sounds an alarm and switches off an electric bulb.

Gas such as LPG can catch fire if it collects in a room. The MQ-2 sensor notices the gas early. The Arduino Uno then turns on the buzzer and tells the relay to cut power to the bulb.

This is a learning project. It is not a certified safety device.

## Block diagram

&#91;embedded content: gas leak system block diagram\]

Solid boxes are your listed parts and the mains supply. Dashed boxes are the optional IoT upgrade.

## Components

| Component | What it does | Quantity |
| --- | --- | --- |
| Arduino Uno | The brain: reads the sensor and controls the other parts | 1 |
| MQ-2 gas sensor module | The nose: senses LPG, smoke and similar gases | 1 |
| Active buzzer, 5V, 2-pin | The alarm: makes a loud beep | 1 |
| Relay module, 5V, 1 channel | A switch that the Arduino controls | 1 |
| AC bulb and holder | The electrical load that gets switched off | 1 |
| Fuse and holder, 1A | Protects the mains side if something shorts | 1 |
| Breadboard and jumper wires | Join the low-voltage parts | 1 set |
| USB cable | Powers the Arduino and uploads the code | 1 |
| Closed plastic box | Covers the relay and mains wiring | 1 |

## Safety first

**230V mains can kill, so a qualified person should wire the bulb side.**

- Wire and check everything with the mains plug removed.
- Keep the relay, fuse and all mains joints inside a closed box.
- A relay can spark when it switches. Keep the relay box and bulb away from where gas could collect.
- During a real gas leak, do not touch electrical switches or light a flame. Close the gas valve if safe, open doors and windows, and leave.
- From outside, call [1906, India's LPG leak helpline](https://india.gov.in/directory/helpline).

## Circuit diagram

&#91;embedded content: gas leak system circuit diagram\]

Wires that hop over each other are not joined; a dot marks a join.

| From | To |
| --- | --- |
| MQ-2 VCC | Arduino 5V |
| MQ-2 GND | Arduino GND |
| MQ-2 AO | Arduino A0 |
| Buzzer + | Arduino D8 |
| Buzzer - | Arduino GND |
| Relay VCC | Arduino 5V |
| Relay GND | Arduino GND |
| Relay IN | Arduino D7 |
| Mains live, through the fuse | Relay COM |
| Relay NO | Bulb terminal 1 |
| Bulb terminal 2 | Mains neutral |

## How it works

A gas leak turns the buzzer on and the bulb off.

1. The MQ-2 sensor sends a voltage to pin A0. More gas gives a higher voltage.
2. The Arduino reads that voltage as a number from 0 to 1023.
3. At 400 or more, the Arduino treats it as a gas leak.
4. The alarm stays on until the number falls below 350.

| State | Buzzer | Relay | Bulb |
| --- | --- | --- | --- |
| Warm-up, first 2 minutes | Off | Off | Off |
| Safe | Off | On | On |
| Gas leak | On | Off | Off |

The bulb is wired to the relay's NO (normally open) contact. If the Arduino loses power, the bulb goes off.

## Arduino code

Paste this into the Arduino IDE, select Arduino Uno and your port, then click Upload.

```cpp
const int GAS_PIN    = A0;  // MQ-2 AO
const int RELAY_PIN  = 7;   // Relay IN
const int BUZZER_PIN = 8;   // Buzzer +
const int ALERT_PIN  = 9;   // For the IoT upgrade

// Most relay modules switch ON with LOW. If yours is opposite, swap these.
const int RELAY_ON  = LOW;
const int RELAY_OFF = HIGH;

const int GAS_LIMIT  = 400;  // alarm starts at this reading
const int SAFE_LIMIT = 350;  // alarm stops below this reading

bool gasAlarm = false;

void setup() {
  digitalWrite(RELAY_PIN, RELAY_OFF);  // bulb off at start
  pinMode(RELAY_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(ALERT_PIN, OUTPUT);
  Serial.begin(9600);
  Serial.println("Warming up MQ-2 sensor...");
  delay(120000);  // wait 2 minutes
}

void loop() {
  int gas = analogRead(GAS_PIN);  // 0 to 1023

  if (gas >= GAS_LIMIT) {
    gasAlarm = true;
  } else if (gas < SAFE_LIMIT) {
    gasAlarm = false;
  }

  if (gasAlarm) {
    digitalWrite(RELAY_PIN, RELAY_OFF);  // bulb off
    digitalWrite(BUZZER_PIN, HIGH);      // buzzer on
    digitalWrite(ALERT_PIN, HIGH);
  } else {
    digitalWrite(BUZZER_PIN, LOW);       // buzzer off
    digitalWrite(RELAY_PIN, RELAY_ON);   // bulb on
    digitalWrite(ALERT_PIN, LOW);
  }

  Serial.print("Gas reading: ");
  Serial.print(gas);
  Serial.println(gasAlarm ? "  GAS LEAK!" : "  Safe");
  delay(500);
}
```

## Build and test

Test the low-voltage parts fully before any mains wire is connected.

- [ ] Wire the sensor, buzzer and relay with the mains disconnected
- [ ] Upload the code and open Serial Monitor at 9600 baud
- [ ] Wait for the warm-up, then note the reading in clean air
- [ ] Set GAS\_LIMIT 100 to 150 above that reading, and SAFE\_LIMIT 50 below GAS\_LIMIT
- [ ] Blow out a match and let its smoke reach the sensor, with no gas nearby
- [ ] Check that the buzzer sounds and the relay light goes off, then recovers
- [ ] If the relay works the opposite way, swap RELAY\_ON and RELAY\_OFF
- [ ] Have a qualified person connect the mains side, then test with the bulb

| Problem | Likely cause | Fix |
| --- | --- | --- |
| Buzzer always on | Limit too low, or sensor still warming up | Wait longer, then raise the limits |
| Buzzer never sounds | Limit too high, or loose A0 wire | Check the wire, then lower the limits |
| Bulb works the opposite way | Relay module switches ON with HIGH | Swap RELAY\_ON and RELAY\_OFF |
| Bulb never lights | Mains wiring or fuse | Unplug and have a qualified person check |

## IoT upgrade

The listed parts have no Wi-Fi, so add a NodeMCU (ESP8266) board to make this a true IoT system.

| Connect | To |
| --- | --- |
| Arduino D9 | 1 kΩ resistor, then NodeMCU D5 |
| NodeMCU D5 | 2 kΩ resistor, then GND |
| Arduino GND | NodeMCU GND |

The two resistors lower the Arduino's 5V signal to about 3.3V, which the NodeMCU can accept. The code above already sets D9 HIGH during a leak.

The NodeMCU still needs its own program to send a phone alert, for example through Telegram or Blynk.
