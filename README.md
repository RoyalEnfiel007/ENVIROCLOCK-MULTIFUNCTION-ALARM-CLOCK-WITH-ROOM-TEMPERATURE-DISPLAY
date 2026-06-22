# EnviroClock: Multifunction Alarm Clock with Room Temperature Display

## Overview

EnviroClock is an LPC2148-based embedded system that integrates a Real-Time Clock (RTC), alarm functionality, and room temperature monitoring into a single device. The system displays the current time, date, day, and room temperature on an LCD. Users can configure the clock and alarm settings using a keypad, while a buzzer provides alerts when the alarm time is reached. 

---

## Features

* Real-time clock with date and day display
* Room temperature monitoring using LM35 sensor
* User-configurable alarm system
* LCD-based user interface
* Keypad-based time and alarm setting
* External interrupt-driven configuration menu
* Buzzer alert for alarm notifications
* Input validation for RTC and alarm settings

---

## Hardware Requirements

* LPC2148 ARM7 Microcontroller
* 16x2 LCD Display
* LM35 Temperature Sensor
* Matrix Keypad
* Buzzer
* LEDs
* Push Buttons / Switches
* Power Supply

---

## Software Requirements

* Embedded C
* Keil uVision IDE
* Flash Magic

---

## Working Principle

1. The LPC2148 initializes the LCD, RTC, ADC, keypad, LEDs, and external interrupt modules.
2. The RTC continuously provides current time, date, and day information.
3. The LM35 sensor measures room temperature through the ADC.
4. The LCD displays:

   * Current Time
   * Date
   * Day
   * Room Temperature
5. When the current time matches the configured alarm time, the buzzer is activated.
6. The alarm can be stopped by pressing the alarm stop button or automatically after one minute.
7. An external interrupt allows the user to enter configuration mode and:

   * Edit RTC information
   * Set Alarm
   * Exit Menu

---

## Menu Structure

```text
1. EDIT RTC INFO
2. SET ALARM
3. EXIT
```

### RTC Edit Options

```text
1. Hours
2. Minutes
3. Seconds
4. Day
5. Date
6. Month
7. Year
8. Exit
```

All user inputs are validated before updating RTC registers.

---

## Project Flow

```text
Start
  |
Initialize Peripherals
  |
Read RTC Data
  |
Read Temperature from LM35
  |
Display Time, Date & Temperature
  |
Compare Current Time with Alarm
  |
Alarm Match?
   |----No----> Continue Monitoring
   |
   Yes
   |
Activate Buzzer
   |
Wait for Stop Button or Timeout
   |
Continue Monitoring
```

---

## Applications

* Smart Alarm Clock
* Home Automation Systems
* Office Time Management
* Educational Embedded Projects
* Environmental Monitoring Devices

---

## Future Enhancements

* Multiple Alarm Support
* Bluetooth Connectivity
* Mobile App Integration
* EEPROM Storage for Alarm Settings
* Battery Backup
* IoT-Based Remote Monitoring

---

## Author

Embedded Systems Project developed using LPC2148 ARM7 Microcontroller and Embedded C.

---
* Supports alarm configuration through keypad.
* Generates buzzer alerts at scheduled alarm times.
