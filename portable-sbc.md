#### Portable SBC

[This](http://www.southernfriedscience.com/build-a-dirt-cheap-tough-as-nails-field-computer-in-a-pelican-case/) is an intriguing build that puts a BeagleBone into a Pelican case for about $200 plus some 3d printing.

[Microsoft Keyboard](http://www.amazon.com/Microsoft-Wireless-Media-Keyboard-N9Z-00001/dp/B00IICMUWS/ref=as_li_ss_tl?s=electronics&ie=UTF8&qid=1437490539&sr=1-12&keywords=microsoft+wireless+keyboard+and+mouse&linkCode=sl1&tag=soutfriescie-20&linkId=b3b3310ad1aba3c41d9bea4c1de5d821) looks like a fuller sized alternative to the Logitech K400 I currently use.

#### Official Raspberry Pi Display

Using a raspberry pi display, I'm close to achieving what I was after.

Notes:

* Upgrading to 4.4.13 broke the ability to launch emulationstation. It fails to init the SDL display and freezes the computer.
* Installing sixpad to support a PS3controller broke my bluetooth stack! It also led to /usr/lib/bluetooth/bluetoothd regularly losing its execute bit. I guess they were trying to disable one of the bluetooth stacks.
* I believe sixpad was also breaking the retroarch joystick button mappings...
* CaveStory currently exits with a segmentation fault. Not sure why yet.
* Upgrading the raspberry pi firmware blanked out my config.txt. dtparam=audio=on had to be added to re-enable audio. Just insmoding the snd-bcm2835 module wasn't enough.

Parts List:

* Wii U Pro Controller (works)
* Bluetooth speaker (work in progress)
* Battery pack w/ charger. I need one that can be charged and used at the same time!
* 3d printed case (mostly done)

Controller:

* I need to figure out how to map joystick presses to keyboard presses...
