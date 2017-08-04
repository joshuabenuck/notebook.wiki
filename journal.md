## Dev Journal

This is a dev journal to keep track of lessons learned during hacking sessions.

## 08/03/17

#### Web Server on Huzzah

Based on the [example](https://github.com/esp8266/Arduino/blob/master/libraries/ESP8266WiFi/examples/WiFiWebServer/WiFiWebServer.ino).

    #include <ESP8266WiFi.h>
    WiFiServer server(80);
    server.begin();
    WiFiClient client = server.available();
    if (client) ....
    while(!client.available()) sleep(1);
    String req = client.readStringUntil('\r');
    client.flush();
    if (req == "/") // process...
    client.print("response");

TODO: Look up how to structure a json response as that is lighter weight that returning HTML. (Or just use MQTT instead).

#### /dev/ttyUSB0 and Linux

A couple of days ago I moved my arduino dev environment over to my UDOO x86 only to become frustrated by the fact that, by default, my user was unable to (access /dev/ttyUSB0)[https://bbs.archlinux.org/viewtopic.php?id=122180].

Eventually, I used the udev script suggestion. Here's my /etc/udev/rules.d/50-embedded_devices.rules.

> SUBSYSTEMS=="usb", ATTRS{idVendor}=="10c4", GROUP="users", MODE="0666"

This works for my Adafruit Feather Huzzah.

[Good article](https://wiki.archlinux.org/index.php/Udev#Accessing_Firmware_Programmers_and_USB_Virtual_Comm_Devices) with more details on udev rules.

## 08/02/17

I'm working on updating my Boomy the Boombox build. The 8.3 filename restrictions are ridiculous when you are working with MP3's.

Some googling revealed that [long filename support (LFN)](http://forum.arduino.cc/index.php?topic=266620.15) exists, but that it requires some work to [convert from SD to SdFat](http://forum.arduino.cc/index.php?topic=287298.0) to be able to use it.

The gist of it is to replace SD.h references with [SdFat.h](https://github.com/greiman/SdFat) references and then to "extern SdFat SD;" in all libs with an "SdFat SD;" declaration in your main sketch file.

File::name() has been replaced with File::getName(), but it requires a buffer to store the filename. To avoid having to define the buffer, you can instead use File::printName() and pass in a reference to Serial.

I still have some work to retrofit the rest of the sketch to take advantage of this, but the sketch now at least can list all of the files on the SD card! (And it is lot less work than [implementing LFN support](http://elm-chan.org/fsw/ff/00index_e.html) myself.
