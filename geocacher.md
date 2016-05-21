Combine a FRDM-K22F w/ an LCD display and GPS. Create a custom HID device driver which supports uploading a set of geocaches. Provide an easy to use interface for choosing the next to find, showing the hints, and logging the finds.

This may never be developed as it likely requires a paid subscription to the geocaching website, but I'm intrigued by the fact that the K22F gives me the compass sensors needed and playing with navigation algorithms could prove interesting. It is also one of the only ideas I have for using an LCD shield I have laying around. :smile:

A greasemonkey script may make downloading the data easier (if it doesn't violate the TOS).

#### LCD

The most common chipset in these cheap LCD shields seems to be the [ILI9341](https://cdn-shop.adafruit.com/datasheets/ILI9341.pdf). [Here](https://github.com/adafruit/Touch-Screen-Library/blob/master/TouchScreen.cpp) is Adafruit's touch screen library. Most of the libs out there appear to be variants of this one.

Unfortunately, the one I have is the [V1 of the Seeed Studio Touch Shield](http://www.seeedstudio.com/wiki/2.8''_TFT_Touch_Shield_V1.0). It uses the [ST7781R](http://www.dfrobot.com/image/data/DFR0241/ST7781R_datasheet.pdf).