# Processor
## Selection
I choose ESP32 - because I said so.
## Design

# E-paper Display
## Selection

## Design

# Power Supplies
## Power Budget
* ESP32 - worst-case 240mA @ 3.3V ([datasheet page 28](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf))
* Power supply must handle 500mA peaks
## USB Power
Need to decide if LDO or buck is appropriate.
## Battery Power
### Battery Selection
Battery power is 1x AA battery (both NiMH and alkaline).

Peak battery current is 500mA * 5V/1.5V = 1.67A

Nominal battery current: 250mA * 5V/1.5V = 833mA <-- This is what should be used for battery life calculations

[Typical capacities of alkaline batteries](https://www.powerstream.com/AA-tests.htm): 
* 2.0 AHr @ 100mA
* 1.2 AHr @ 500mA
* 0.95 AHr @ 1.0A
### Boost Converter
Boost converter on battery selected is [ETA1036](https://statics3.seeedstudio.com/images/opl/datasheet/310030153.pdf), part is selected because it is in SeeedStudio's open parts list (OPL).
* 40uA quiescent current
* Need to design to full 2A


# USB-to-Serial Converter
Choose [FT230X](https://statics3.seeedstudio.com/images/opl/datasheet/310070030.pdf).

# True Random Number Generator
Possibly add TRNG.

Something like [Infinite Noise TRNG](https://github.com/waywardgeek/infnoise)

# Misc
## Preferred Capacitors
* Capacitor	302010024	YAGEO CC0402KRX7R8BB104	SMD CAP Ceramic 100nF-25V-10%-X7R	YAGEO	0402	0.01