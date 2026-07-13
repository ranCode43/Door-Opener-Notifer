# ESP32 Door Motion Alert

## Overview
This project is a door motion detector built using an ESP32 and an MPU6050 motion sensor. When the door moves or opens, the ESP32 detects that movement and sends a Telegram message to my phone.

This project was built by me, and all of the parts used for this project were bought by me.

---

## Features
- Detects door movement using the MPU6050
- Uses an ESP32 for processing and Wi-Fi connectivity
- Sends Telegram alerts to my phone
- Simple and lightweight design
- Can be mounted directly onto a door

---

## How It Works
The MPU6050 measures acceleration changes. When the door moves, the sensor readings change. The ESP32 checks for motion changes and, if the movement passes a threshold, it sends a Telegram message using Wi-Fi.

---

## Parts Used
- ESP32 Development Board
- MPU6050 Motion Sensor
- Jumper Wires
- USB Cable
- Tape / mounting material
- Optional USB power bank for portable power

All parts for this project were bought by me. See [bom.csv](bom.csv) for details.

---

## Wiring

### Connection Table

| MPU6050 Pin | ESP32 Pin |
|------------|-----------|
| VCC        | 3V3       |
| GND        | GND       |
| SCL        | IO22      |
| SDA        | IO21      |

### Wiring Diagram
Place the wiring diagram image here:

![Wiring Diagram](images/wiring-diagram.png)

Text version: [docs/wiring-diagram.md](docs/wiring-diagram.md)

---

## Images
Add project images to the `images/` folder:

### Finished Build
![Finished Build](images/finished-build.jpg)

### ESP32
![ESP32](images/esp32.jpg)

### MPU6050
![MPU6050](images/mpu6050.jpg)

### Mounted on Door
![Mounted on Door](images/mounted-on-door.jpg)

---

## Firmware
Code lives in:

```
firmware/src/main.cpp
```

This code:
- connects the ESP32 to Wi-Fi
- reads the MPU6050 motion data
- detects movement above a threshold
- sends a Telegram message

---

## Folder Structure
```
esp32-door-motion-alert/
├── README.md
├── journal.md
├── bom.csv
├── .gitignore
├── firmware/
│   ├── platformio.ini
│   └── src/
│       └── main.cpp
├── images/
└── docs/
    └── wiring-diagram.md
```

---

## Setup Instructions

1. **Wire the sensor** using the table above.
2. **Create a Telegram bot** via BotFather and get your bot token.
3. **Get your chat ID** by messaging your bot, then checking `https://api.telegram.org/bot<TOKEN>/getUpdates`.
4. **Edit `firmware/src/main.cpp`** and replace:
   - `YOUR_WIFI_NAME`
   - `YOUR_WIFI_PASSWORD`
   - `YOUR_BOT_TOKEN`
   - `YOUR_CHAT_ID`
5. **Upload** using PlatformIO or Arduino IDE.

---

## Future Improvements
- Add a battery-powered portable version
- Improve motion filtering
- Detect open vs close more accurately
- Add a buzzer or LED indicator
- Add a web dashboard

---

## Notes
This project was assembled and documented by me. All parts used in this build were bought by me.

## Author
Ranen Gizaw
