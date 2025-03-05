The IPEM PiHat makes use of a number of different GPIO's, both from the ESP32-C6 and PCA9671 GPIO Expander.

## I2C

The I2C bus taken from the Pi-Header is shared with onboard devices.

### Pi-Header
* SDA GP02 (Pin 3)
* SCL GP03 (Pin 5)

### Devices
* DS3231 RTC (Address 0x68)
* TMP102 Temperature Sensor (Address 0x4A)
* ADS1115 ADC (Address 0x4B)
* MCP4720 DAC (Address 0x62)
* 24C64 EEPROM (Address 0x55)
* PCA9671 GPIO Expander ([Addresses](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/wiki/PCA9671-Addressing))

## SPI

The SPI bus taken from the Pi-Header is shared with onboard devices.

### Pi-Header
* MOSI GP10 (Pin 19)
* MISO GP9 (Pin 21)
* SCLK GP11 (Pin 23)
* /CS0 GP8 (Pin 24)
* /CS1 GP7 (Pin 26)

### Devices
* ATM90E36 Energy Monitor (MOSI, MISO, SCLK)
* ATM90E36 Energy Monitor (/CS can be configured to either)
 * /CS1
 * PCA9671 P11


