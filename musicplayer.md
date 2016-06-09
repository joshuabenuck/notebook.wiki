### Goal

Make a music player using some (mostly) idle components:

* VMUSIC2: Bought when I first started dabbling with electronics.
* Particle Core
* 16x2 LCD Display
* Old 2gb USB drive
* A RadioShack PIR sensor
* RGB LED

### Enclosure Ideas

The parts will be housed in a custom 3d printed enclosure. 65mm high, 80mm wide on the inside, and (at least) 65mm deep.

* Started with 80 mm cube (used in Lync Status Lights project)
* Have a 20mm base with an inductive power transmitter that I'd like to reuse
* Need top to be 80mm wide on the inside instead of the outside
* Which means the top and bottom will not align anymore
* Maybe use the extra width to make a stand that fits over the base?
* Top should contain an LED / be printed in Natural PLA
* Front to house LCD and motion detector
* Left to house speaker
* Right to house buttons

Measurements

* Display: 71.5 x 27
* Display PCB: 80.6 x 36
* PIR Bulb: 23.5 x 23.5
* With jumpers: 27
* Jumpers: 11 tall
* PIR PCB: 35 wide x 25 tall
* Speaker: 40 diameter
* VMUSIC2 w/ drive: 54 x 61
* Core: 37 x 20

### Feature Ideas

* Play all songs on the drive
* Show name of current song on the display
* Buttons to navigate (until then, just play once power is applied?)
* Send song name up to particle cloud
* Allow music to be restarted via a phone interface
* Be inductively powered

### VMUSIC2 Resources

* [Vinculum Firmware Manual](http://www.ftdichip.com/Firmware/Precompiled/UM_VinculumFirmware_V205.pdf)
* [VMUSIC Firmware](http://www.ftdichip.com/Firmware/Precompiled.htm) - Place in the root of the USB drive and call it ftrfb.ftd.
* [Post](http://www.picaxeforum.co.uk/showthread.php?7426-VDrive2-VMusic2-firmware-upgrade) that explains the firmware upgrade process.
* [VMUSIC2 Datasheet](http://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_VMUSIC2.pdf)

### FTDI Cable

* [SO Post](http://electronics.stackexchange.com/questions/93683/correct-usb-to-rs-3-3-5-0-logic-level-cable) - Explains that the FTDI 3v3 cable has 5v tolerant I/O pins.

### LCD

* [Adafruit Tutorial](https://learn.adafruit.com/character-lcds/character-vs-graphical-lcds) on hooking up the LCD to an arduino.
* [LCD Datasheet](https://cdn-shop.adafruit.com/product-files/181/p181.pdf)
* [Adafruit Product Page](https://www.adafruit.com/products/181)
* [Techniques](http://electronics.stackexchange.com/questions/2574/arduino-hooking-up-lcd-without-pot) for using the LCD without a potentiometer.