# Processor
## Selection
I choose [ESP32](https://espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf) - because I said so.
## Design

# E-paper Display
## Selection

## Design
### Bias Supply Design
The E-paper display requires a positive and negative voltage rail.  There is a controller inside the display but power components need to be outside.

This supply is a boost topology with another tap to generate a symetric (or mostly symetric) negative voltage.

Another example of this supply is here: ![boost converter with additional negative rail](http://m.eet.com/media/1188717/powertip60_01.jpg)

This supply has a current sense resistor on the low-side of the switching FET (signal RESE), the scale in the controller is unknown.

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

### Battery Connector
* [Keystone Catalog](http://keyelco.com/userAssets/file/M65p11.pdf)
### Boost Converter
<strike>Boost converter on battery selected is [ETA1036](https://statics3.seeedstudio.com/images/opl/datasheet/310030153.pdf), part is selected because it is in SeeedStudio's open parts list (OPL) </strike>.
* 40uA quiescent current
* Need to design to full 2A

Boost regulator requirements:
* minimum switch current 1.5A (0.5A * 3.3V/1.1V)
* Low quiescent current (< 50uA)
* Synchronous (This could be waived)

Possible parts:
* Linear Tech: [LTC3528](http://www.linear.com/product/LTC3528)

# USB-to-Serial Converter
Choose [FT230X](https://statics3.seeedstudio.com/images/opl/datasheet/310070030.pdf).

In order to program it, certian pins need to be driven a certian way, this is unclear how to do with the lower-cost FT230X.  Good example of how it is done with ESP8266 is [here](http://www.limpkin.fr/index.php?post/2014/11/27/A-Development-Board-for-the-ESP8266-03).

Another example (that I can't find the schematic is [here](https://github.com/kriswiner/ESP8285)). 

# True Random Number Generator
Possibly add TRNG.

Something like [Infinite Noise TRNG](https://github.com/waywardgeek/infnoise)

# Misc
## Preferred Capacitors
* Capacitor	302010024	YAGEO CC0402KRX7R8BB104	SMD CAP Ceramic 100nF-25V-10%-X7R	YAGEO	0402	0.01
* Capacitor	302010019	YAGEO CC0402MRX5R5BB475	SMD CAP Ceramic 4.7uF-6.3V-20%-X5R	YAGEO	0402		0.01
* Capacitor	302010111	YAGEO CC0603KRX5R6BB475	SMD CAP Ceramic 4.7uF-10V-10%-X5R;	YAGEO	0603		0.01
* Capacitor	302010103       YAGEO CC0603KRX5R6BB106	SMD CAP Ceramic 10uF-10V-10%-X5R	YAGEO	0603	0.02
* Capacitor	302010138	YAGEO CC0603KRX7R9BB104	SMD CAP Ceramic 100nF-50V-10%-X7R	YAGEO	0603	0.01
* Capacitor	302010139	YAGEO CC0603KRX7R8BB105	SMD CAP Ceramic 1uF-25V-10%-X7R	        YAGEO	0603	0.01
* Capacitor	302010171	YAGEO CC0805MKX5R5BB226	SMD CAP Ceramic 22uF-6.3V-20%-X5R;	YAGEO	0805	0.024
* Capacitor	302010178	YAGEO CC0805KKX5R8BB106	SMD CAP Ceramic 10uF-25V-10%-X5R	YAGEO	0805	0.015
* Capacitor	302010183       Murata GRM31CR60J107ME39L	SMD CAP Ceramic 100uF-6.3V-20%-X5R	Murata	1206	0.109
* Capacitor	302020025	AVX TAJC107K010RNJ	SMD CAP Tantalum 100uF-10V 10%	AVX	AVX-C	0.125
# References 
* [ESP-WROVER-KIT V3](https://dl.espressif.com/dl/schematics/ESP-WROVER-KIT_SCH-3.pdf)
* [ESP-WROVER-KIT V2](https://dl.espressif.com/dl/schematics/ESP-WROVER-KIT_SCH-2.pdf)
* [ESP-WROVER-KIT V1](https://dl.espressif.com/dl/schematics/ESP32-DevKitJ-v1_sch.pdf)
* [ESP32 Core Board V2](https://dl.espressif.com/dl/schematics/ESP32-Core-Board-V2_sch.pdf)
* [SHA 2017 Badge Design](https://github.com/SHA2017-badge/PCB)
* [FT230X Breakout](https://www.digikey.com/product-detail/en/ftdi-future-technology-devices-international-ltd/UMFT230XB-01/768-1117-ND/)