Welcome to the PlasticFlowers wiki!

#### To duplicate the contents of the ESP8266 (ESP-WROOM-02 module) on a my-babys-got-led board:

* Download [this esptool.py](https://raw.githubusercontent.com/espressif/esptool/master/esptool.py).  The one we got with pip didn't work.
* Edit the first line of the file from `#!/usr/bin/env python` to `#!/usr/bin/env python3`
* Run `chmod +x esptool.py`
* Using a 3.3 V logic level CP2102 module (or generic 3.3 V USB UART), connect:

| CP2102 | my-babys-got-led *Serial* header |
| ------ | -------------------------------- |
| GND    | GND                              |
| TXD    | RX                               |
| RXD    | TX                               |

* Connect the SOURCE board (board to read firmware from) and turn on ATX power supply
* Locate pins GND and 0 on header P1.  Keeping GND and 0 shorted together with a piece of wire, briefly press and release RESET, then remove the shorting link.
* Run at shell prompt `./esptool.py --port /dev/ttyUSB0 read_flash 0x000000 0x400000 esp8266-backup-4M.img`
* When command completes, remove SOURCE board and connect DESTINATION board in same way as above (both serial and power).
* Repeat shorting link and reset as above.
* Run at shell prompt `./esptool.py --port /dev/ttyUSB0 write_flash 0x000000 esp8266-backup-4M.img`
* When command completes, remove serial connection, then press RESET button to start running the program.
* If SOURCE board was correctly configured and working, you should now see DESTINATION board on the Wifi.

@pkharvey did this