As I hack on various projects, I occasionally make changes to existing projects that could be contributed back. This is a listing of those changes.

 * SkyReaders - A slight modification of a Linux port of a program to read Skylander data. This enabled it to work for me though I'm not sure the current approach is one that should be merged upstream.
 * LUFA - On a Teensy 2.0, the descriptor request was getting truncated because the max packet size was 32 bytes. This broke enumeration under Linux. The fix was to use a function call that didn't honor the max packet size which matches the behavior of the device being emulated.
 * vusb-analyzer - Modification to enable a terminal based version of the tool. Currently housed in my github fork of the project. This also includes a collection of unit tests written to help understand how the existing code works.
 * hterm - Documentation contains some typos. lib.storage instead of lib.Storage. document.quertByDescriptor instead of document.queryByDescriptor.
 * nwjs - Documentation contains a few typos. Need to write them down next time.
 * [Adafruit USB Hacking Tutorial](https://learn.adafruit.com/hacking-the-kinect/determine-the-descriptors) - References lvr.com (now a fashion website) instead of janaxelson.com (home of Lakeview Research). Feedback submitted on 02/16/16.
 * Atom Electron - Pull request for updating the build instructions on Windows. (Merged!)