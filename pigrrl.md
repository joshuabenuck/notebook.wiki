## Pocket PiGrrl

### Current build issues

* Bottom buttons don't always trigger / sometimes stick
* Right arrow doesn't always trigger
* Occasional [chirping](http://forums.adafruit.com/viewtopic.php?f=8&t=92488&p=474226) from speakers. [Post](http://northernhope.blogspot.com/2015/12/pocket-pigrrl-retropie-in-your-pocket.html) with picture of wiring that may help.
* Using wheezy instead of a jessie based image

### Hardware

* [Enable touch screen](https://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi/software-installation) - Turns out the default image doesn't have the touch screen enabled!
* Default image also had the processor [overclocked](http://elinux.org/RPiconfig) with a value for over_voltage of 6.

### Theme

* Modified simple theme
* [Theme documentation](http://aloshi.com/emulationstation)

### Blogs

* [Gaming on the Raspberry Pi](http://dosonthepi.blogspot.co.uk/) - Running DOS games on the pi via emulationstation.
* [Games List](https://www.raspberrypi.org/forums/viewtopic.php?t=51794) - List of games that run on the pi.
 
### Games

* Originally designed for emulators

#### inventwithpython.org content

* Added ability to run python scripts
* Current batch taken from inventwithpython.org and modified to work on the pigrrl.

#### [WebFoot Games](http://www.webfootgames.com/pi/)

* These appear to require glibc 2.17 which is on Jessie. Wheezy uses 2.13.
* [Thread](https://www.raspberrypi.org/forums/viewtopic.php?f=78&t=133603&sid=90fe396b6331d870f83542d33969920a&start=50) with new game announcements.
* [Page](https://webfootgames.itch.io/) of games w/ screenshots!

#### Directory of games from other sources

* [List](https://wiki.archlinux.org/index.php/List_of_games)
* [OpenTyrian](http://dosonthepi.blogspot.co.uk/2015/02/install-opentyrian.html) - I remember playing this when I was younger.
* [RPiMan](http://www.newsdownload.co.uk/pages/RPiPiMan.html) - Pac man look alike written in python.
* [PacMan](http://pinproject.com/pacman/pacman.htm) - More full featured pac man clone, but runs very slowly on the pi.
* [NJAM](http://njam.sourceforge.net/)

### Cave Story

* [Fan Site](http://www.cavestory.org/download/cave-story.php)

### Emulators

* [rpix86](http://rpix86.patrickaalto.com/) - Apparently faster than dosbox

### glibc 2.17

* [glibc 2.19](http://mirrordirector.raspbian.org/raspbian/pool/main/g/glibc/) binaries are in the raspbian repo.
* Run "dpkg -x ." to extract
* [Post](http://stackoverflow.com/questions/33519640/why-i-cannot-override-search-path-of-dynamic-libraries-with-ld-library-path) about how libraries are loaded under Linux. Helped when troubleshooting why my manual copy of glibc 2.19 wasn't being loaded.

### Jessie Upgrade

* [Adafruit guide](https://learn.adafruit.com/pocket-pigrrl/software) to the original wheezy based install. Should be usable to create a jessie based build.
* [PiGrrl 2 image](https://learn.adafruit.com/pigrrl-2/software) - I'm curious if this is Jessie based. Unfortunately, there's no high level step by step like the last one.

### rpi-update / apt-get upgrade

* Do not run either of these commands! It will break your PiTFT! Here's the [official FAQ](https://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi/faq) on the subject.
* curl -SLs https://apt.adafruit.com/add | sudo bash; sudo apt-get install adafruit-pitft-helper: Taken from [adafruit](https://blog.adafruit.com/2015/03/09/new-pitft-package-beta-release-now-with-pi-2-support-please-try-it-out/).
* adafruit-pitft-helper -t 22: Don't say that you want the console to be displayed on the screen. It will cause constant flickering between the console and EmulationStation.
* There will also be errors showing up about files missing in /opt/vc including one about bcm_host.so or something like that.
* apt-get install raspberrypi-bootloader=1.20150309-1 libraspberrypi0=1.20150309-1 libraspberrypi0-bin=1.20150309-1 libraspberrypi0-dev=1.20150309-1: Command to fix the display / restore the missing files.
* 