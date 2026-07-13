# Project Journal - ESP32 Door Motion Alert

## Project Idea
I wanted to make a small smart door motion detector using an ESP32 and an MPU6050. The main goal is to detect when a door opens or moves and send a message to my phone through Telegram.

## Why I Made This
I made this project because I wanted to build something useful with the ESP32 and motion sensor, and learn more about Wi-Fi communication, sensor input, and sending alerts from hardware to my phone.

## Materials
- ESP32 Development Board
- MPU6050 Motion Sensor
- Jumper Wires
- USB Cable
- Tape / mounting materials

All parts used for this project were bought by me.

## Build Process
First, I connected the ESP32 and the MPU6050 (power, ground, SCL, SDA) and tested I2C communication between them.

Then I set up the software: installed the ESP32 board support and MPU6050 libraries, and tested reading acceleration values from the sensor.

Next, I created a Telegram bot and got the bot token and chat ID, and used that in the ESP32 code so the board could send messages over Wi-Fi.

Finally, I combined sensor reading and Telegram messaging into one project. When the sensor detects movement over a set threshold, the ESP32 sends a message.

## Problems I Ran Into
- The board wasn't detected correctly by the computer at first — had to install the CP210x driver.
- Keeping the MPU6050 connected reliably during temporary wiring was tricky, and I had to double check the I2C pins were correct.

## What I Learned
- Wiring an MPU6050 to an ESP32
- I2C communication
- Reading acceleration values from a motion sensor
- Connecting an ESP32 to Wi-Fi
- Creating a Telegram bot
- Sending HTTP requests from the ESP32

## Current Status
The project detects door movement and sends alerts to Telegram. It can be improved further with cleaner mounting and more accurate motion detection.

## Future Improvements
- Improve the motion threshold
- Make a more permanent mounted version
- Use a battery pack
- Maybe add an LED or buzzer for local alerts

## Final Note
This project was built and documented by me, and all parts used were bought by me.
