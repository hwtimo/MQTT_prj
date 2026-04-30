# MQTT_prj
Mathew — AI-Powered Smart Workspace Assistant

Voice-controlled smart workspace system built at a hackathon. Integrates multiple ESP32 microcontrollers with Google Gemini AI via MQTT messaging to control lighting, animations, a countdown timer, and a motorized cable winder — all through natural language commands.


Demo

"Hey Mathew, focus mode" → Green LEDs turn on, matrix displays focus animation, 25-minute Pomodoro timer starts automatically.


"Chill mode" → Blue LEDs on, snowflake animation plays on LED matrix, LCD displays mood.


"Roll up the cable" → Stepper motor winds the cable roller.


System Architecture
[Browser / Voice Input]
        |
        v
[Flask Server + Gemini AI]   ← Natural language → JSON command
        |
        v
[HiveMQ MQTT Broker]         ← Publishes to topic channels
        |
   _____|_____________________
   |           |             |
   v           v             v
[ESP32 #1]  [ESP32 #2]  [ESP32 #3]
8x8 Matrix  RGB LED     Stepper Motor
LCD Display 7-Seg Timer Cable Winder
            Buzzer
MQTT Topics:

room/display — Emotion animations on LED matrix + LCD
room/lighting — RGB LED mood lighting
room/timer — Countdown timer start/stop/pause
room/motor — Cable winder trigger


Features

Voice-controlled mood lighting — Warm (red), Focus (green), Chill (blue)
Gemini AI NLP — Converts freeform commands into structured JSON device instructions
Preset commands — Instant response for common phrases, AI fallback for everything else
LED matrix animations — Custom pixel-art animations per mood (snowflake, sun, crosshair)
Pomodoro timer — Auto-starts 25-minute focus session with 7-segment display and buzzer alarm
Motorized cable winder — Voice-triggered stepper motor
WPA2-Enterprise WiFi — Compatible with university/enterprise networks (SFUNET-SECURE)


Hardware
ComponentPurposeESP32 × 3Microcontrollers for each device cluster8×8 LED Matrix (MAX7219)Mood animations16×2 I2C LCDStatus displayRGB LED (Red/Green/Blue)Mood lighting4-digit 7-segment displayCountdown timerStepper motor (28BYJ-48)Cable winderBuzzerTimer alarm

Tech Stack
Firmware: C++ (Arduino framework), PubSubClient, ArduinoJson, MD_MAX72xx, SevSeg, LiquidCrystal_I2C
Backend: Python, Flask, Paho MQTT, Google Gemini API (gemini-2.0-flash-lite)
Protocol: MQTT over HiveMQ public broker

How It Works

User speaks or types a command in the web UI
Flask server receives the command via POST /voice-command
If it matches a preset → uses hardcoded JSON instantly
Otherwise → sends to Gemini API with a structured system prompt
Gemini returns a JSON array of device commands
Flask publishes each command to the appropriate MQTT topic
Each ESP32 subscribes to its topic and executes the command

Example Gemini output for "I need to study":
json[
  {"device": "lighting", "color": "focus"},
  {"device": "display", "emotion": "moodFocus"},
  {"device": "timer", "action": "start", "duration": 1500}
]

Project Structure
mathew/
├── app.py              # Flask server + Gemini AI + MQTT publisher
├── static/
│   └── index.html      # Web UI with voice input
├── firmware/
│   ├── ESP1_emotion/   # LED matrix + LCD controller
│   ├── ESP2_LED_Timer/ # RGB lighting + 7-seg timer
│   └── ESP3_wind_up/   # Stepper motor controller
└── README.md

Setup
Backend
bashpip install flask flask-cors google-genai paho-mqtt
python app.py
Firmware

Open each ESP folder in Arduino IDE
Set your WiFi credentials in the config section
Flash to each ESP32
All devices auto-connect to MQTT broker on boot


Challenges

WPA2-Enterprise WiFi — University network required esp_eap_client implementation; standard WiFi.begin() was insufficient
Multi-device MQTT coordination — Designing a clean topic structure so each ESP32 only processes relevant commands
AI response parsing — Handling Gemini's occasional markdown-wrapped JSON with fallback strip logic


Built At
SFU Hackathon — Team project. Led hardware-software integration architecture, MQTT communication layer, and Flask + Gemini backend.

What's Next

 Ultrasonic sensor for occupancy detection (auto on/off)
 Motion sensor for productivity tracking
 Voice-controlled temperature adjustment
 Local Edge AI inference (remove cloud dependency)
