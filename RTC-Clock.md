Libraries that are used for RTC implementation:
- [NTPClient](https://github.com/arduino-libraries/NTPClient)
- [ESP32 Wifi](https://github.com/espressif/arduino-esp32/tree/master/libraries/WiFi)
- [I2C RTC](https://github.com/cvmanjoo/RTC)
- [Wire (I2C)](https://github.com/espressif/arduino-esp32/tree/master/libraries/Wire)

Datasheet
- [Datasheet](https://www.elecrow.com/download/DS3231.pdf?srsltid=AfmBOop4AML5uG_nJeaTD3GWvjAqQzWMx1ejLxBGWtO2Z1rqv34SyiHt)

## 10/31/2024 (Truong)

### I2C connection
- To calculate resistor for I2C pullup, used https://www.ti.com/lit/an/slva689/slva689.pdf?ts=1730373190625 as reference.
- For testing, used 5k for pullup

### RTC interface
- DS3231 has a simple library called RTC (https://github.com/cvmanjoo/RTC)
- Allows for easy setup of time, date, and alarms.

## 11/8/2024 (Truong)

### Parameters
- For integration, needed to have saved parameters that can be used to pick if the clock needed an update to the WiFi server.
- Used Parameters to save values such as time update, sleep time, and UTC offset for RTC.



