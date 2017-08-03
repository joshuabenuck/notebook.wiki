## Dev Journal

This is a dev journal to keep track of lessons learned during hacking sessions.

## 08/02/17

I'm working on updating my Boomy the Boombox build. The 8.3 filename restrictions are ridiculous when you are working with MP3's.

Some googling revealed that [long filename support](http://forum.arduino.cc/index.php?topic=266620.15) exists, but that it requires some work to [convert from SD to SdFat](http://forum.arduino.cc/index.php?topic=287298.0) to be able to use it.

The gist of it is to replace SD.h references with SdFat.h references and then to "extern SdFat SD;" in all libs with an "SdFat SD;" declaration in your main sketch file.

File::name() has been replaced with File::getName(), but it requires a buffer to store the filename. To avoid having to define the buffer, you can instead use File::printName() and pass in a reference to Serial.

I still have some work to retrofit the rest of the sketch to take advantage of this, but the sketch now at least can list all of the files on the SD card!
