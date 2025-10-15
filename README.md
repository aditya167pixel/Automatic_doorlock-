# Automatic_doorlock-
Project Overview

This project implements an automatic door lock system using a microcontroller (Arduino/ESP8266), RFID module, keypad, and servo motor. The system allows secure access by verifying a PIN code or authorized RFID card, and controls a servo-based lock automatically.

Features

RFID Access: Unlock the door with authorized RFID cards/tags.

Keypad Access: Unlock the door by entering a correct PIN.

LCD Display: Shows system status, prompts, and access notifications.

Servo Motor Control: Automates the locking and unlocking of the door.

Security Alerts: Displays “Wrong PIN” or “Unauthorized Access” messages.

Components Required
Component	Quantity	Description
Arduino / ESP8266	1	Microcontroller
RC522 RFID Module	1	For RFID card access
4x4 Keypad	1	For PIN entry
Servo Motor	1	Controls the lock mechanism
LCD Display (I2C recommended)	1	Shows status messages
Jumper Wires	As needed	Connections
Breadboard / PCB	1	Circuit assembly
Circuit Diagram

Connect RFID module to SPI pins of the microcontroller.

Connect Keypad using digital pins.

Connect Servo to PWM-enabled pin.

Connect LCD via I2C (SDA, SCL pins).

(Optional: Include a labeled circuit diagram image here.)

Working

Power ON: LCD shows “System Ready”.

RFID Access:

Scan an authorized card → door unlocks → LCD shows “Access Granted”.

Unauthorized card → LCD shows “Access Denied”.

PIN Access:

Enter correct PIN → door unlocks.

Wrong PIN → LCD shows “Incorrect PIN”.

Door Locking:

Servo rotates to lock or unlock the door automatically.

Installation / Usage

Upload the Arduino/ESP8266 code to your microcontroller.

Connect all components as per the circuit diagram.

Power the system using 5V supply.

Add RFID cards or set PIN codes in the program.

Code Structure

main.ino → Main program file

RFID_Module.h → Handles RFID read/write

Keypad_Module.h → Handles keypad input

Servo_Control.h → Controls locking mechanism

LCD_Display.h → Shows messages on LCD
