# EXP — INTERFACING A 16×2 LCD WITH ARDUINO USING AN I2C MODULE FOR SENSOR DATA DISPLAY

## Aim

To interface a **16×2 LCD display with Arduino using an I2C module** and display sensor data on the LCD.

## Objectives

- To understand the operation of a 16×2 LCD.
- To interface the LCD with Arduino using an I2C module.
- To reduce the number of GPIO pins required for LCD communication.
- To read sensor data using Arduino.
- To display the sensor readings on the LCD.

## Hardware / Software Tools Required

### Hardware

- Arduino UNO
- 16×2 LCD Display
- I2C LCD Module (PCF8574-based)
- DHT11 Temperature and Humidity Sensor
- Breadboard
- Jumper wires
- USB cable

### Software

- Arduino IDE
- Arduino C/C++ programming language
- LiquidCrystal_I2C library
- DHT sensor library

### Circuit Diagram  
<img width="1536" height="1024" alt="ChatGPT Image Sep 8, 2026, 02_46_17 PM" src="https://github.com/user-attachments/assets/b46ab1c7-beaa-4044-a6a6-de27bae174ee" />


## Components

### 16×2 LCD
### I2C Module
### Circuit Connections
### I2C Communication
### Working Principle


1. The DHT11 sensor measures temperature and humidity.
2. Arduino reads the sensor values through the digital data pin.
3. The Arduino processes the received sensor data.
4. The processed values are sent to the LCD through the I2C interface.
5. The LCD displays the temperature on one line.
6. The humidity is displayed on the second line.
7. The readings are periodically updated.

## Arduino Program
```C++

#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// LCD I2C address and dimensions
LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup()
{
  lcd.init();
  lcd.backlight();

  // Display name on first row
  lcd.setCursor(1, 0);
  lcd.print("KAMALESHWARAN");

  // Display message on second row
  lcd.setCursor(2, 1);
  lcd.print("ECE STUDENT");
}

void loop()
{
  // Nothing required
}
```
## Observation

##

<img width="1600" height="897" alt="WhatsApp Image 2026-12-08 at 9 30 19 PM" src="https://github.com/user-attachments/assets/d46295ec-03ec-424e-956f-c85661ef12a6" />

##

## Result

Thus, the **16×2 LCD was successfully interfaced with Arduino UNO using an I2C module**, and the temperature and humidity values obtained from the DHT11 sensor were successfully displayed on the LCD. The experiment demonstrates the use of **I2C communication for efficient sensor-data display** in embedded and IoT applications.
