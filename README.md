# ESP32-RFID-Attendance-System
An ESP32-based RFID attendance management system with web dashboard, Google Sheets integration, admin authentication, and attendance tracking.
# ESP32 RFID Attendance System

An IoT-based attendance management system built using ESP32 and RFID technology. The system automates student attendance tracking and provides a web-based dashboard for monitoring attendance records.

##  Project Overview

This project uses an ESP32 microcontroller and an RFID reader to identify students through their RFID cards.

When a registered student scans their card, the system records their attendance and updates the attendance data.

The system also includes an administrator authentication mechanism and a web-based dashboard.

##  Features

- RFID-based student identification.
- Automatic attendance recording.
- ESP32-based embedded system.
- Web-based admin dashboard.
- Google Sheets integration.
- Admin authentication using RFID.
- Attendance duration tracking.
- Student activity and credit tracking.
- LCD display for system status.
- Buzzer notifications.
- Wi-Fi connectivity.

##  Hardware Components

- ESP32 DevKit V1
- MFRC522 RFID Reader
- RFID Cards/Tags
- I2C LCD Display
- RTC Module
- Push Buttons
- Buzzer
- Connecting Wires
- Power Supply

##  Software & Technologies

- Arduino IDE
- Embedded C/C++
- ESP32 Arduino Framework
- HTML, CSS, JavaScript
- Google Apps Script
- Google Sheets

##  Working Principle

1. ESP32 initializes the RFID reader and other peripherals.
2. Students scan their registered RFID cards.
3. The system identifies the card and records attendance.
4. Attendance information is synchronized with Google Sheets.
5. Administrators can access the dashboard after RFID authentication.
6. Students can track their attendance and earned credits.

##  Repository Structure

- `Firmware/` – ESP32 source code.
- `Hardware/` – Circuit diagrams and hardware connections.
- `Dashboard/` – Dashboard documentation.
- `Documentation/` – Setup instructions and working principles.
- `Images/` – Project photographs.

##  Project Objective

To develop an affordable, automated and reliable attendance management system using embedded systems and IoT technologies.

##  Developed By

ECE Student Project  
Government Engineering College, Bikaner

---

**Status:** Under Development
