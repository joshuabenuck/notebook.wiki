## Dev Journal

This is a dev journal to keep track of lessons learned during hacking sessions.

## 08/08/17

#### Back Sliding

Today started off well. Boomy was used by my kids for the majority of the day. Additional tracks were added remotely (and on battery power). The 1200mah battery lasts for quite a while.

The most fun part came when we used it to play an audio version of "hide and go seek". As soon as it was suggested I immediately wished we could put it into a special mode which had a delayed start and volume ramp and infinite repeat of the selected track. As it was, the game was too easy so it became a mad dash to get to it first which increased the risk of breakage.

After the kids went to bed I shaved off some unwanted delays in a few of the MP3s using Audacity. The [initial tutorial](http://manual.audacityteam.org/man/tutorial_editing_an_existing_file.html) section gave me all the info needed to perform that operation. (Select the area to remove, hit Ctrl-Alt-K to delete it, and export).

A quick google search later gave me the info needed to [increase the volume](https://www.iskysoft.com/video-editing/how-to-increase-volume-in-audacity.html) of another MP3 which was much quieter than the rest. Hint: Ctrl-A Effects -> Amplify.

When uploading a change to allow the zero key to play a track, things took a turn for the worse. The board got stuck in bootloader mode. Removing it from the case, removing the battery, removing the MP3 wing, trying a different cord, trying the [recommended fix](https://learn.adafruit.com/adafruit-huzzah-esp8266-breakout/faq) of [tying GPIO0 to ground and connecting EN to RST](https://forums.adafruit.com/viewtopic.php?f=19&t=91951&p=475182&sid=06b0492ed9b837e03a401b30b04b556d#p475182), and even trying to [reflash the firmware manually](https://nodemcu.readthedocs.io/en/master/en/flash/) all failed.

Eventually I removed the feather from the breadboard only to have my UDOO x86 lock up on me. After a reboot the manual flash process worked and life went back to normal. (These lock ups remind me of what my Chromebook used to do when I had too many tabs open, but in that case a watchdog timer eventually kicked in and reset the system). Here are the commands used to reflash.

    jbenuck@udoo:/family/src/esptool$ python esptool.py --port /dev/ttyUSB0 erase_flash
    esptool.py v2.1-beta1
    Connecting....
    Detecting chip type... ESP8266
    Chip is ESP8266
    Uploading stub...
    Running stub...
    Stub running...
    Erasing flash (this may take a while)...
    Chip erase completed successfully in 14.5s
    Hard resetting...

    jbenuck@udoo:/family/src/esptool$ python esptool.py --port /dev/ttyUSB0 write_flash -fm qio 0x00000 ../nodemcu-flasher/Resources/Binaries/0x00000.bin 
    esptool.py v2.1-beta1
    Connecting....
    Detecting chip type... ESP8266
    Chip is ESP8266
    Uploading stub...
    Running stub...
    Stub running...
    Configuring flash size...
    Auto-detected Flash size: 4MB
    Flash params set to 0x0040
    Compressed 46768 bytes to 30429...
    Wrote 46768 bytes (30429 compressed) at 0x00000000 in 2.7 seconds (effective 138.4 kbit/s)...
    Hash of data verified.

    Leaving...
    Hard resetting...

Note that the firmware used in the above came from the [nodemcu-flasher](https://github.com/nodemcu/nodemcu-flasher) project. Since it was immediately overwritten with the arduino firmware the fact that it was out of date didn't matter.

As an aside: There's an intriguing [service](https://nodemcu-build.com/) which allows you to generate your own NodeMCU firmware with just the features you want in it.

## 08/07/17

It's been a disappointingly slow night. The paint job is now complete enough to put the case together enough to let the kids use it. A 1200mah 3.7v battery was added to allow it to be a bit portable. The USB connection is way too far inset for my liking, but the case design needs to be modified to fix it (or the breadboard needs to be removed).

As an aside: A power switch, battery level monitor, battery, and easily accessible power port are quickly becoming must haves for many projects.

Next up was starting work on the web UI. A visualization of the remote was added. I reminded myself of some CSS tricks which I commonly need. On the bright side, fewer of these are requiring Google searches.

Once the remote was displayed, I turned my attention to establishing an MQTT connection from the browser at which point I ran into a bump. In order to connect over MQTT in the browser, you have to use websockets and mosquitto, by default, disables websockets support when it is compiled.

Moving to electron would allow this to be sidestepped, but also limits how quickly mobile support can be added.

Decisions, decisions...

## 08/06/17

#### File Manipulation Adventures

ESP8266WebServer has support for file uploads and downloads, but the example code doesn't support anything other than 8.3 filenames. After swapping out the headers, redefining the SD variable, and making one more line change, it now supports LFNs. (The server is extremely slow, but digging into [this issue](https://github.com/esp8266/Arduino/issues/1853) may allow me to speed it up once my needs motivate me to spend the time.)

With that code integrated a local file named notes can be uploaded as /edit/testing via curl by:

    curl -v -F "data=@notes;filename=/edit/test" boomy.local/edit

And the text "Lorem ipsum" can be [uploaded](https://stackoverflow.com/questions/2198470/javascript-uploading-a-file-without-a-file) as /edit/testing via Javascript by:

    var formData = new FormData();
    var blob = new Blob(['Lorem ipsum'], { type: 'plain/text' });
    formData.append('data', blob, '/edit/testing');
    var request = new XMLHttpRequest();
    request.open('POST', 'http://boomy.local/edit');
    request.send(formData);

I still haven't figured out how to echo the contents of the file I want uploaded via curl (aka the equivalent of the Javascript code).

With the ability to upload a file naturally comes the desire to delete a file which can be done by sending the message /remove/*path* via MQTT. The web server also supports file creation and deletion, but I haven't exercised that functionality yet.

#### Boomy

My latest Boomy code is checked in with an updated readme. While writing that I realized it still isn't in a state where it can be easily used by anyone else, but I have some ideas on how to change that!

My oldest son and I did some painting of the physical build. There's a lot less orange, but it still doesn't look as nice as the three color print done by Adafruit. One of these days I'll buy some black and white filament!

#### Linux Desktops

Sometimes Linux desktops are so baffling difficult to configure that I wonder why I still love Linux so much!

Case in point is trying to figure out how to add a [launcher button to Unity](https://askubuntu.com/questions/829099/ubuntu-16-04-how-do-i-add-remove-pinned-apps-to-unity-launcher-via-terminal). I ended up using the *alacarte* utility as I didn't want to mess with manually creating a .desktop file. What I should have just done is redirected arduino's output to /dev/null as I just wanted to stop seeing the console output in the terminal I used to launch it.

## 08/05/17

#### Thoughts

The MQTT interface is really starting to take shape. The core number buttons can now be remapped w/ the state saved to and loaded from the SD card.

SD file rename, upload, and download are still missing. There is very little bounds checking or error handling throughout the code. What I have now is in a state where it would be worthwhile committing.

I'm not sure if I am going to tackle remapping keys to something other than playing MP3s, painting the enclosure, assembling the enclosure, creating a web UI, reworking it to work offline, or reworking it to work stand alone (w/ web interface) next.

There's lots still to do!

#### Conciseness vs robustness

First off, higher level languages like Python, Java, and C++ have totally spoiled me...

Take the following code. It contains two solutions to finding the index of the next slash.
    size = sizeof("/track/")-1;
    if (strncmp((char*)payload, "/track/", size) == 0) {
      // Solution option #1
      char* p = (char*)&payload[size];
      char* slash_index = p;
      // TODO: bounds checking?
      while(*slash_index != '/') slash_index++;

      // Solution #2
      int i = size;
      int slash_i = i;
      while(payload[slash_i] != '/' && slash_i < length) slash_i++;
    }

The first option is nice as it is very concise, but to implement bounds checking requires some pointer arithmetic to determine when you are about to walk off the end of the buffer.

The second option is overall simpler and safer. Writing both side by side helped illustrate the trade offs. Though now I realize that finding the next slash is the wrong problem to solve.

The code needs to extract an int which should come after the slash, but before the next slash. I either need to store all chars until the slash in a buffer (in order to call atoi while ignoring the rest of the string) or I need to just manually do the conversion in the loop (my now preferred approach).

#### Writing in order to avoid analysis paralysis

There are times when coding when the solution which presents itself is workable, but feels somehow off. I find when I choose to avoid implementing the solution at hand, progress to a better solution is slowed or stopped. Lesson? Implement it. A better solution, if there is one, will present itself as you experience the less ideal solution.

#### Boomy

Current set of commands:

* /play/*path to file*
* /stop
* /vol+, /vol-, /volmax
* /press/[0-9]
* /list, /list/*path*
* /tracks, /tracks/save
* /track/[0-9], /track/[0-9]/*path to file*

#### Available RAM on an Arduino

I just [ran across](http://forum.arduino.cc/index.php?topic=213683.0) this interesting code snippet. Not sure it works on an ESP8266.

    #ifdef __arm__
    // should use uinstd.h to define sbrk but Due causes a conflict
    extern "C" char* sbrk(int incr);
    #else  // __ARM__
    extern char *__brkval;
    extern char __bss_end;
    #endif  // __arm__
    
    /** Amount of free RAM
    * \return The number of free bytes.
    */
    int FreeRam() {
      char top;
    #ifdef __arm__
      return &top - reinterpret_cast<char*>(sbrk(0));
    #else  // __arm__
      return __brkval ? &top - __brkval : &top - &__bss_end;
    #endif  // __arm__
    }

## 08/04/17

#### Progress!

Boomy can now play any file stored on the SD card including the ones with LFN's.

Commands currently supported:

* list
* /play/path of mp3 file
* stop

The *list* command needs some work so it includes the pathname with each entry instead of indenting them under the name of the directory. Even with the very long mp3 names on the SD card, only about half of the available message size is taken so this should be sufficient for my needs.

Next up is improving the consistency of command names, implementing a rudimentary UI, implementing file rename, supporting downloading files from the SD card, supporting uploading of new files, implementing dynamic assignments of mp3s to IR buttons, normalizing the volume of the mp3s, and completing the physical build.

#### C functions and other things

* memset(array, 0, sizeof(array)) zeros out the array (assuming compilers haven't started automatically doing that yet).
* sizeof("string literal") includes the null terminator (strlen does not).
* &(array[0]) gives the address of the first element in an array.
* [Pointer arithmetic](https://www.cs.umd.edu/class/sum2003/cmsc311/Notes/BitOp/pointer.html) is fun.

#### On eliminating checked in secrets

One of the challenges with developing in the open relates to how to publish code which has to deal with secrets which you do not want openly published. One of the most common is code which contains WiFi credentials. The common practice in the ESP8266 Arduino community is to have two variables in the sketch which have default values that you need to replace with your own credentials, but this is annoying if you want to then upstream a change (or later publish a derived work)!

My original thought to solve this was to just create a config.h and then swap out my version for the generic version before checking in, but this also requires a lot of manual effort if you are to keep the name the same. A previous project I worked on used the *config.h.example" approach. This then allows *config.h* to be put in gitignore and there is no longer any risk of WiFi credentials being checked in by accident.

Since my Boomy project has an SD card, I decided to just store the credentials in files on the card itself. For projects which don't have ready access to an SD card, I think I'll use EEPROM storage similar to [this example](https://github.com/chriscook8/esp-arduino-apboot/) (though I'm more likely to use the AP mode to allow you to choose a pre-existing network or just have the device serve as the mobile access point for the project as a whole).

## 08/03/17

#### MQTT

Boomy is now running PubSubClient. It responds to "play" and "stop" commands (though play isn't parameterized yet). When attempting to implement a "list" command, I encountered a limitation in the File::printName function. It doesn't return the number of chars it uses so I don't know how much of my buffer is used (and I didn't see a stream oriented API for publishing offhand).

Next time I need to see if I can either a) loop until I find the first null byte to detect how many bytes were used or b) do a deeper dive into the PubSubClient API to see if there is stream oriented API I missed.

My goal is to allow for complete filename / directory management via this interface. A non-MQTT interface will likely be used to support file upload and download.

#### Random (aka: need to record these somewhere so I can close the tabs)

One the annoyances with using my RPi3 touchscreen is that if the screen has blanked, the touchscreen is still active so the when you touch to wake the device up, you end up clicking on something random!

At first I thought [this thread](https://askubuntu.com/questions/766731/i-need-to-permanently-disable-the-touchscreen-input-ubuntu-16-04) provided a solution, but it actually disables the touchscreen which means I cannot wake up the system using the touchscreen!

     xinput --list
     xinput disable ID

[This thread](https://unix.stackexchange.com/questions/88119/xorg-ignore-first-click-event-when-resuming-from-screen-blanking) has some promising recommendations for how to work around it. And [here](https://wiki.archlinux.org/index.php/Display_Power_Management_Signaling) are some commands for controlling when the screen blanks.

A semi-related item I've had is to have my RPi2 turn on the TV when the XBox controller is turned on. Here's what I think would need to be done.

* Detect when the controller is turned on or off. Would udev rules allow me to do this or does this require writing something which talks to the driver directly since there is a USB wireless receiver always connected (and always on)?
* Run a command to use [HDMI CEC](https://en.wikipedia.org/wiki/Consumer_Electronics_Control) to turn on the TV and unmute or the reverse when the controller turns off. (Maybe even change inputs?)

For my Boomy, I'm converting some MP4s to MP3s. Initially I used VLC, but [ffmpeg](https://askubuntu.com/questions/35457/converting-aac-to-mp3-via-command-line) is a more approachable / scriptable option.

> The most appropriate command line tool is the ffmpeg utility available to be installed via the software center/synaptic manager.

> A command line example would be something like this for Constant Bitrate Mode (CBR):

    ffmpeg -i inputfile.m4a -c:a libmp3lame -ac 2 -b:a 190k outputfile.mp3

> Or even better for Variable Bitrate Mode (VBR):

    ffmpeg -i inputfile.m4a -c:a libmp3lame -ac 2 -q:a 2 outputfile.mp3

> More information on mp3 encoding with FFmpeg can be seen here:

> [FFmpeg MP3 Encoding Guide](https://trac.ffmpeg.org/wiki/Encode/MP3)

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
