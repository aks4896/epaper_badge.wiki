# Flashing Instructions
1. Get code [from MicroPython](https://micropython.org/download/#esp32)
2. Erase flash

`./esptool.py --chip esp32 erase_flash`

3. Flash MicroPython

`esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 ../micropython_esp32/esp32-20170718-v1.9.1-219-g3580284e.bin`

4. Get tool to flash code:

`https://github.com/adafruit/ampy`