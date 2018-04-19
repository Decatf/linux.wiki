| Peripheral Type  | Hardware | Mainline Driver |
| ------------- | ------------- | ------------- |
| Analog Digital Converter  | stmpe811  | P  |
| Audio  | wm8994  | P  |
| Battery  | max17042  | Y  |
| Camera  |   |   |
|  - front  | s5k5ccgx  | N  |
|  - back  | s5k6bbgx  | N  |
| Charger  | unknown  | N  |
| CPU Temperature Sensor  | nct1008  | Y  |
| Display Panel  | cmc623  | N  |
| GPS  | bcm4751  | N  |
| GPU  | tegra host1x  | Y  |
| HDMI Connector  | sii9234  | Y  |
| Sensors  |   |   |
|  - gyroscope  | mpu3050  | N  |
|  - accelerometer  | kxtf9  | N  |
|  - compass  | ak8975  | N  |
|  - light sensor  | bh1721fvc  | Y  |
| Touch Digitizer  | mxt1386  | Y  |
| Vibration Motor  | isa1200  | N  |
| Voltage Regulators  | tps6586x  | Y  |
| Wifi / Bluetooth  | bcm4330  | Y  |
| 3G Modem  | xmm6260  | N  |
| 3.5mm Jack  | sec_jack  | N  |
| 30-pin accessory port  | unknown | N  |

### Analog Digital Converter (stmpe811)
 * STMPE811 is a multi function GPIO Expander / ADC / Touchscreen controller
 * p4wifi uses only the ADC functionality
 * Mainline has an mfd driver for STMPE. ADC functionality is implemented out of tree.

### Audio (wm8994)
 * Audio output works with mainline driver.
 * Audio microphone input does not work.
   * It relies on board specific details which have yet to be deconstructed.

### Display Panel
 * The display panel itself is LTN101AL03-801.
 * The display panel is driven by a CMC623 chip.
 * There are two variants of display.
   * CMC623 (LSI). Display clock: 68.9 Mhz.
   * CMC623F (Fujitsu). Display clock: 76 Mhz.
#### Quirks:
 * Changing the pll driving the display will result in display glitch (a.k.a. Rolling Screen).
   * To avoid this, must not change pll clock or assert resets.
 * Non-standard Tegra DC pin output polarity.

### Wifi
#### Quirks:
 * Must use sdio_reset_comm() to power on the wifi chip.
 * See commits:
   * mmc: Add new API call 'sdio_reset_comm' for resetting communication with an SDIO device 
   * mmc: sdio: fix sdio_reset_comm() to take care of UHS card reset
