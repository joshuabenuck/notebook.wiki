## Why JTAG?

Because it is cool?

JTAG allows you to single step code running directly on the processor. It also allows you to peek into memory locations, set breakpoints, modify code on the fly, and other black magic.

## How can I use it?

You need your device to expose JTAG pins and then you need to attach a JTAG adapter to those pins.

  * [This](https://www.adafruit.com/products/1369) SEGGER J-Link sold by Adafruit is the one I've been considering. It's cheap at $70 (non-commercial, education use only!).
  * Dangerous Prototypes [Bus Blaster](http://dangerousprototypes.com/docs/Bus_Blaster) is another one to explore. It's only $35 or $45.

## Is it supported?

The short answer is "sort of".

### Teensy

I was initially intending to get a JTAG programmer for my Teensy 3.1 as it could help with working on a USB host implementation.

Here are the challenges:

1. It requires [soldering](http://mcuoneclipse.com/2014/08/09/hacking-the-teensy-v3-1-for-swd-debugging/) directly to pins on the CPU. Though finding a tool like [this](http://www.hobbyking.com/hobbyking/store/__27195__Atmel_Atmega_Socket_Firmware_Flashing_Tool.html) would eliminate that requirement.
2. You also either need to cut two traces on the board or you need to find a way to pull a reset signal on the secondary MCU down to ground (see the comments section for the latter technique).

What? Secondary MCU? Yes, the Teensy has a secondary MCU which contains the bootloader which is CLOSED SOURCE! You can buy a preprogrammed chip from PJRC [here](https://www.pjrc.com/store/ic_mini54_tqfp.html) or for newer designs [here](https://www.pjrc.com/store/ic_mkl02.html). I was quite disappointed when I ran across this though I can understand why this code isn't released. It's the secret sauce that enables arduino compatibility.

The [littlehelper](http://www.appfruits.com/2015/12/little-helper/) is an awesome example of a custom teensy based project. It even has an ipod like scroll wheel, a battery indicator, and the ability to power the device on / off at the press of a button!

Note the "future debug enable" section of the page on the [mk102](https://www.pjrc.com/store/ic_mkl02.html). It looks like Paul is intending to make it easier to use JTAG programmers with the Teensy.

In the meantime, an intriguing alternative is to use one of the [Freedom development boards](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards:FREDEVPLA?tid=vanFREEDOM). They cost about as much as a Teensy, but are larger, don't use quite the same chip, and contain extra components. [Here is a beginner's guide](https://www.element14.com/community/docs/DOC-68209/l/read-me-first-freedom-beginners-guide) that provides a good overview of the series. [This](https://www.element14.com/community/docs/DOC-53804/l/review-for-frdm-k20d50m-the-first-freescale-freedom-board-for-the-kinetis-k-mcus-serie-arm-cortex-m4) describes the now discontinued K20 based model, but it worth a read.

| Model | Cost | Status | Features | Notes |
|-------|------|--------|----------|-------|
| [FRDM-K20D50M](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards/freescale-freedom-development-platform-for-the-kinetis-k20-usb-mcus:FRDM-K20D50M) | $18-$20 | K20 Based / EOL | Touch / Accel / LED / Buttons | Closest to Teensy. Only supports OpenSDA 1.0 (proprietary) |
| [FRDM-K22F](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards/freescale-freedom-development-platform-for-kinetis-k22-mcus:FRDM-K22F) | $30 | [K22 Based](http://cache.nxp.com/files/soft_dev_tools/doc/user_guide/FRDM-K22F-QSG.pdf) | Accel / LED / Buttons | Optional micro SD slot. Supports OpenSDA v2.1 |
| [FRDM-K64](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards/freedom-development-platform-for-kinetis-k64-k63-and-k24-mcus:FRDM-K64F) | [$35](https://www.element14.com/community/docs/DOC-65944/l/freedom-development-platform-for-kinetis-k64-k63-and-k24-mcus#overview) | K64 Based | Accel / LED / Ethernet / Micro SD | Supports OpenSDA v2.0 |
| [FRDM-KL26Z](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards/freedom-development-platform-for-kinetis-kl16-and-kl26-mcus-up-to-128-kb-flash:FRDM-KL26Z) | $15 | [KL26 Based](http://cache.freescale.com/files/soft_dev_tools/doc/user_guide/FRDM-KL26Z_QSG.pdf) | LED | No Headers. Only supports OpenSDA v1 (proprietary) |

An interesting property of this design is that it supports arduino shields and has a separate programming port which will make USB host development much easier.

Note: Older revisions of the firmware require an old version of Windows in order to update to a version that supports Linux and new Windows releases. [Here](https://www.element14.com/community/docs/DOC-65460/l/opensda-update-instructions-for-freescale-freedom-development-boards-for-windows-81-and-linux) is an article on the process.

So, which to choose? All of the processors in the K and L families seem to support USB on-the-go so any should work for my purposes. Only the K64F and the K22F support OpenSDAv2+. The K64F has an ethernet connection which is a bit bulky for my immediate project. The locked / closed source nature of v1 makes me wary. The KL26z, KL27z, or KL46z are the v1 boards that interest me (and are $9+ cheaper).

| Digikey | Quantity | Unit Cost |
|---------|----------|------|
| [FRDM-K22F-ND](http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=189388475&uq=635903819463655367) | 1 | $29 |
| [FRDM-KL26Z-ND](http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=189388516&uq=635903819463655367) | 1 | $20 |
| [S7074-ND](http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=189388529&uq=635903819463665362) | 1 | $0.98 |
| [S7076-ND](http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=189388553&uq=635903819463665362) | 2 | $1.23 |
| [S7078-ND](http://www.digikey.com/scripts/DkSearch/dksus.dll?Detail&itemSeq=189388559&uq=635903819463665362) | 1 | $1.42 |

### RPi

The RPi doesn't look like it requires hardware modification to actually use JTAG, but [this technique](http://sysprogs.com/VisualKernel/tutorials/raspberry/jtagsetup/) requires that you hack a cable. It includes warnings about the potential to damage things if not hooked up correctly.

### BBB

This BeagleBone supports it the best of the three, but the easiest way to add it involves a $39 adapter which then forever increases the height of the board.

  * [Adapter](http://www.tincantools.com/JTAG/BeagleBone-Black-JTAG-Adapter-Kit.html) - Here's the store link.
  * [Manual](http://www.tincantools.com/wiki/Flyswatter2_BeagleBone_Black_How_To#Connecting_the_Flyswatter2_to_the_BeagleBone_Black) - And the manual. The pictures show pretty vividly that you only want to do this if absolutely required and that your final project will need to use a separate BBB. In other words, this is for development only.

## Conclusion

My conclusion is that using JTAG on these boards should only be done if you cannot find another way to achieve your goals. It is fairly expensive even with an EDU JTAG adapter and it either modifies your board or runs the risk of destroying it.