The IPEM PiHat makes use of a number of different GPIO's, both from the ESP32-C6 and PCA9671 GPIO Expander.

## I2C

The I2C taken from the Pi-Header is shared with onboard devices.

### Pi-Header
* SDA Pin 3 (ESP32-C6 GP22)
* SCL Pin 5 (ESP32-C6 GP23)

### Devices
* DS3231 RTC (Address 0x68)
* TMP102 Temperature Sensor (Address 0x4A)
* ADS1115 ADC (Address 0x4B)
* MCP4720 DAC (Address 0x62)
* 24C64 EEPROM (Address 0x55)
* PCA9671 GPIO Expander ([Addresses](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing))


