# Processor
## Selection

## Design

# E-paper Display
## Selection

## Design

# Power Supplies
## Power Budget
* ESP32 - worst-case 240mA @ 3.3V ([datasheet page 28](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf))
* Power supply must handle 500mA peaks
## USB Power
## Battery Power
### Battery Selection
Battery power is 1x AA battery (both NiMH and alkaline).

Peak battery current is 500mA * 5V/1.5V = 1.67A

Nominal battery current: 250mA * 5V/1.5V = 833mA <-- This is what should be used for battery life calculations

Typical capacities 
### Boost Converter
Boost converter on battery selected is [ETA1036](https://statics3.seeedstudio.com/images/opl/datasheet/310030153.pdf), part is selected because it is in SeeedStudio's open parts list (OPL).
* 40uA quiescent current
* Need to design to full 2A


# USB-to-Serial Converter

# True Random Number Generator
Possibly add TRNG.

Something like [Infinite Noise TRNG](https://github.com/waywardgeek/infnoise)