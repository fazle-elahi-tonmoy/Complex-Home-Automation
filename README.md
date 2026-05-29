# Complex Home Automation System

A feature-rich ESP32-based Home Automation System that combines **ESP RainMaker cloud connectivity**, **IR remote control**, **manual switching**, **GSM notifications**, **sensor monitoring**, and a **built-in device setup interface** into a single standalone solution.

Unlike many IoT projects that require firmware modification to change WiFi credentials or user settings, this system provides a complete on-device setup experience using an OLED display and navigation interface. Users can configure WiFi, provision the device to ESP RainMaker, update phone numbers, monitor sensors, and control appliances without modifying the source code.

---

# Project Demonstration

![Complex Home Automation System](images/Home_automation_device_sampel.jpg)

The system integrates multiple control methods into a single platform:

* ESP RainMaker App Control
* Local Manual Control
* IR Remote Control
* GSM Notification System
* Sensor Monitoring
* OLED User Interface
* WiFi Provisioning
* QR Based Device Setup

---

# Features

## Multiple Appliance Control Methods

Each appliance can be controlled through:

* ESP RainMaker Mobile App
* Manual Physical Switches
* IR Remote Control
* Automation Rules

This redundancy ensures the system remains usable even if WiFi connectivity becomes unavailable.

---

## ESP RainMaker Integration

The system is integrated with ESP RainMaker, providing:

* Cloud Connectivity
* Mobile App Control
* Device Monitoring
* Scheduling
* Scene Automation
* Remote Access

Users can control appliances from anywhere through the internet.

---

## Built-in WiFi Provisioning

Unlike traditional IoT projects, WiFi credentials do not need to be hardcoded.

The system supports:

* First-Time WiFi Setup
* WiFi Reconfiguration
* Network Switching
* Factory Reset

all directly from the device.

---

## QR Code Based Device Provisioning

A QR code is generated/displayed for simplified ESP RainMaker onboarding.

Benefits:

* Faster Setup
* No Manual Entry
* User Friendly Provisioning
* Reduced Configuration Errors

---

## OLED User Interface

The OLED display provides:

* Current Device Status
* WiFi Information
* Relay Status
* Sensor Readings
* Setup Menus
* Provisioning Information
* GSM Status

This allows the device to operate independently without requiring a mobile application.

---

## IR Remote Control

The system supports appliance control using a standard infrared remote.

The firmware contains predefined IR command mappings for:

```text
Relay 1
Relay 2
Relay 3
Relay 4
Relay 5
Relay 6
Relay 7
Relay 8
```

Additional commands are used for navigation and special functions.

Benefits:

* No Mobile Required
* Quick Access
* Familiar User Experience

---

## Manual Switching

Physical switches remain functional regardless of:

* Internet Availability
* WiFi Status
* Cloud Connectivity

This ensures uninterrupted operation.

---

## GSM Notification System

The system supports GSM-based communication.

Functions include:

* SMS Alerts
* Device Notifications
* User Communication
* Status Reporting

GSM communication provides an additional layer of reliability beyond internet-based notifications.

---

## Sensor Monitoring

The device continuously monitors environmental data.

Possible monitored parameters include:

* Temperature
* Humidity
* Device Status
* Power Status

Sensor values are displayed on both:

* OLED Display
* ESP RainMaker Application

---

## EEPROM Configuration Storage

Critical settings are stored in non-volatile memory.

Stored parameters include:

```text
Phone Numbers
Device Settings
Provisioning Data
User Preferences
System Configuration
```

This ensures settings are preserved even after power loss.

---

# Hardware Used

| Component       | Purpose                  |
| --------------- | ------------------------ |
| ESP32           | Main Controller          |
| OLED Display    | User Interface           |
| Relay Module    | Appliance Switching      |
| GSM Module      | SMS Notifications        |
| IR Receiver     | Remote Control           |
| Manual Switches | Local Control            |
| Sensors         | Environmental Monitoring |
| Power Supply    | System Power             |

---

# System Architecture

```text
                     ESP RainMaker Cloud
                               │
                               ▼
                         WiFi Router
                               │
                               ▼
                           ESP32
                               │
 ┌──────────────┬──────────────┬──────────────┐
 │              │              │              │
 ▼              ▼              ▼              ▼

OLED         Relays       GSM Module     IR Receiver

 │              │              │              │

 ▼              ▼              ▼              ▼

User      Appliances      SMS Alerts     Remote Control

                               │

                               ▼

                           EEPROM
```

---

# Relay Control System

The relay subsystem controls electrical loads.

Examples:

* Lighting
* Fans
* Chargers
* Decorative Lighting
* Smart Plugs
* Household Appliances

Relay states are synchronized across:

* ESP RainMaker
* Manual Switches
* IR Remote
* OLED Display

---

# IR Remote Control System

The firmware contains dedicated IR decoding logic.

Example Command Mapping:

```text
Button 1 → Relay 1
Button 2 → Relay 2
Button 3 → Relay 3
Button 4 → Relay 4
...
```

Workflow:

```text
Remote Button Press
        ↓
IR Receiver
        ↓
Code Decoding
        ↓
Relay Selection
        ↓
State Toggle
        ↓
Display Update
        ↓
RainMaker Synchronization
```

This ensures that appliance states remain synchronized regardless of the control method used.

---

# ESP RainMaker Integration

The project utilizes ESP RainMaker for:

## Remote Control

Users can control appliances from anywhere.

---

## Scheduling

Examples:

```text
Turn On Light at 6 PM

Turn Off Fan at Midnight

Run Appliance for 30 Minutes
```

---

## Automation

Users can create automation rules directly from the application.

---

## Device Monitoring

Current device status can be viewed remotely.

---

# WiFi Provisioning Process

The device includes a complete provisioning workflow.

## First Startup

```text
Power On
     ↓
No WiFi Found
     ↓
Provisioning Mode
     ↓
QR Code Display
     ↓
RainMaker Pairing
     ↓
WiFi Credentials Received
     ↓
Connected
```

---

## Reconfiguration

Users can:

* Change Router
* Update WiFi Password
* Factory Reset Device

without reflashing firmware.

---

# GSM Alert System

The GSM subsystem provides:

## SMS Notifications

Possible alerts:

```text
Device Restarted

Internet Disconnected

Critical System Event

User Notifications
```

---

## Remote Communication

Stored phone numbers receive alerts directly from the device.

---

# Phone Number Management

Phone numbers can be updated without modifying source code.

Workflow:

```text
User Menu
      ↓
Phone Number Setup
      ↓
EEPROM Save
      ↓
Permanent Storage
```

Benefits:

* Easy Maintenance
* User Friendly
* No Firmware Updates Required

---

# EEPROM Storage Architecture

The system uses EEPROM to store permanent configuration.

Typical data includes:

```text
WiFi Configuration

Phone Numbers

System Preferences

User Settings

Relay Defaults
```

Benefits:

* Persistent Storage
* Fast Access
* Power Loss Protection

---

# OLED User Interface

The OLED display serves as the primary local interface.

Functions:

## Device Status

```text
WiFi Connected

RainMaker Connected

GSM Ready
```

---

## Sensor Display

```text
Temperature
Humidity
System State
```

---

## Configuration Menus

```text
WiFi Setup

Phone Number Setup

Device Reset

Provisioning
```

---

# Working Principle

The complete operation sequence is:

```text
Power On
      ↓
System Initialization
      ↓
EEPROM Load
      ↓
WiFi Connection
      ↓
RainMaker Connection
      ↓
Sensor Monitoring
      ↓
User Control
      ↓
Relay Switching
      ↓
Status Synchronization
      ↓
Notification Processing
```

---

# Repository Structure

```text
Complex_Home_Automation/

├── Home_Automation_Advanced.ino
├── callback.ino
├── Relay.ino
├── sensor.ino
├── gsm.ino
├── phone_number.ino
├── IR_Control.ino
├── startup.ino
├── reset.ino
├── IRcode.h
│
├── images/
│   └── Home_automation_device_sampel.jpg
│
└── README.md
```

---

# Advantages of This Design

Compared to traditional home automation systems:

✅ Multiple Control Methods

✅ Cloud Connectivity

✅ Offline Operation

✅ GSM Backup Communication

✅ Built-in User Interface

✅ WiFi Provisioning

✅ EEPROM Configuration Storage

✅ Mobile Application Control

✅ Expandable Architecture

---

# Future Improvements

Potential future upgrades include:

* Energy Monitoring
* Voice Assistant Integration
* Smart Meter Support
* MQTT Integration
* OTA Firmware Updates
* Camera Module
* AI-Based Automation
* Occupancy Detection
* Power Consumption Analytics

---

# Educational Value

This project demonstrates several important embedded systems concepts:

* IoT Device Design
* ESP RainMaker Integration
* WiFi Provisioning
* EEPROM Data Management
* Relay Control
* Infrared Communication
* GSM Communication
* Human Machine Interfaces
* Cloud Connectivity
* Home Automation Architecture

It serves as an excellent reference project for students interested in modern IoT-enabled smart home systems.
