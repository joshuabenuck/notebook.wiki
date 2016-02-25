## Printer Upgrades

My printer doesn't get as much use as it could due to some reliability and quality issues. This section outlines the upgrades that have the greatest chance at improving the situation.

Links to reference in the process:

* [Pegasus Build Instructions](https://drive.google.com/file/d/0B80A_woXoRWdMkhVUWs5WXVyZW8/view)
* [i3v Build Instructions](https://drive.google.com/file/d/0B80A_woXoRWdQXRtazhsR1ltUE0/view)
* [Firmware links](https://drive.google.com/file/d/0B80A_woXoRWdWVhMZ1hZVlRiVVE/view)

#### Firmware upgrade

My current firmware is modified to use the pin for the extra extruder as the pin for the X carriage because something is wrong with that port on the RAMPS board (and not the arduino as I tried replacing that).

Those changes are lost on a hard drive somewhere if I even still have them. Changes to the firmware are required to support the extruder and hot end changes. If the Z stop change is to be implemented, the firmware likely needs to be based off of the latest released upstream.

Unfortunately, the zip file from MakerFarm doesn't contain any indication of the git revision that was used as its base.

I wrote a quick [python script](https://github.com/joshuabenuck/notebook/blob/master/findthatrev.py) that diffed Configuration.h from the MakerFarm download with those in different revisions on the 1.0.x branch of Marlin. My hope is that this will give me a reasonable number of differences to grok. These changes will then manually need to be applied on the tip of the Marlin source.

There may be an easier way to a) get the git revision info or b) modify the Marlin tip firmware to work with my bot.

That said, 362 revisions back from the latest 1.0.x checkin is revision "92782f9". That's the revision my script says is the closest with only 93 lines different. Down from a high in the 700's. The script looked back 643 revisions before I stopped it as the number was climbing back up (590 at the time).

The diffs in this revision look to be solely the ones needed to configure the firmware for the i3v!

Program output:

    Previous HEAD position was 92782f9... Merge pull request #1 from illuminarti/Fix
    _E_Speed
    HEAD is now at 1f74ef4... Merge pull request #441 from bkpsu/Marlin_v1
    350: 126
    Previous HEAD position was 1f74ef4... Merge pull request #441 from bkpsu/Marlin_
    v1
    HEAD is now at 038d405... Corrected #endif in language.h
    351: 126
    Previous HEAD position was 038d405... Corrected #endif in language.h
    HEAD is now at 2438b34... Merge pull request #439 from STB3/Marlin-language.h-re
    pair
    352: 126
    Previous HEAD position was 2438b34... Merge pull request #439 from STB3/Marlin-l
    anguage.h-repair
    HEAD is now at 7f62246... Merge pull request #425 from kefir-/m928_logging
    353: 126
    Previous HEAD position was 7f62246... Merge pull request #425 from kefir-/m928_l
    ogging
    HEAD is now at 8686792... Merge pull request #434 from DDRBoxman/Marlin_v1
    354: 126
    Previous HEAD position was 8686792... Merge pull request #434 from DDRBoxman/Mar
    lin_v1
    HEAD is now at 9a38cad... Merge pull request #430 from STB3/GLCD_128x64_dots
    355: 126
    Previous HEAD position was 9a38cad... Merge pull request #430 from STB3/GLCD_128
    x64_dots
    HEAD is now at 7a5c474... Update Configuration.h
    356: 126
    Previous HEAD position was 7a5c474... Update Configuration.h
    HEAD is now at 9f2862c... Merge pull request #414 from whosawhatsis/Marlin_v1
    357: 120
    Previous HEAD position was 9f2862c... Merge pull request #414 from whosawhatsis/
    Marlin_v1
    HEAD is now at 9fb8bd5... Merge pull request #433 from whosawhatsis/bang-mode
    358: 120
    Previous HEAD position was 9fb8bd5... Merge pull request #433 from whosawhatsis/
    bang-mode
    HEAD is now at aa816ee... Merge pull request #432 from blddk/Marlin_v1
    359: 115
    Previous HEAD position was aa816ee... Merge pull request #432 from blddk/Marlin_
    v1
    HEAD is now at 590225b... Merge pull request #428 from ryanturner/Marlin_v1
    360: 113
    Previous HEAD position was 590225b... Merge pull request #428 from ryanturner/Ma
    rlin_v1
    HEAD is now at d6ce63c... Merge pull request #411 from STB3/Marlin_w_STB_Board_s
    upport
    361: 113
    Previous HEAD position was d6ce63c... Merge pull request #411 from STB3/Marlin_w
    _STB_Board_support
    HEAD is now at 92782f9... Merge pull request #1 from illuminarti/Fix_E_Speed
    362: 93
    Previous HEAD position was 92782f9... Merge pull request #1 from illuminarti/Fix
    _E_Speed
    HEAD is now at b3ebb71... Merge pull request #408 from STB3/Marlin_with_ATmega12
    84p_Sanguino_on_023_support
    363: 93
    Previous HEAD position was b3ebb71... Merge pull request #408 from STB3/Marlin_w
    ith_ATmega1284p_Sanguino_on_023_support
    HEAD is now at 4eb81a6... Only compile the new extruder offset code if you have
    multiple extruders.
    364: 93
    Previous HEAD position was 4eb81a6... Only compile the new extruder offset code
    if you have multiple extruders.
    HEAD is now at 3e9cd33... Merge pull request #383 from dob71/jeff
    365: 93
    Previous HEAD position was 3e9cd33... Merge pull request #383 from dob71/jeff
    HEAD is now at de3dec7... Also show the tune menu when USB printing.
    366: 103
    Previous HEAD position was de3dec7... Also show the tune menu when USB printing.    
    HEAD is now at 63da4dc... Merge pull request #398 from DanieleSdei/Marlin_v1
    367: 103
    Previous HEAD position was 63da4dc... Merge pull request #398 from DanieleSdei/M
    arlin_v1
    HEAD is now at 7eb9811... Merge pull request #397 from codenamepawel/patch-1
    368: 103
    Previous HEAD position was 7eb9811... Merge pull request #397 from codenamepawel
    /patch-1
    HEAD is now at 2f60e32... Fixed #394
    369: 103
    Previous HEAD position was 2f60e32... Fixed #394
    HEAD is now at 5e2abfc... Merge pull request #391 from STB3/Marlin_with_SD-Card_
    Change_Menu
    Low was at 362 with 93 lines different.

There are a few revisions at which the config file differs this little so more investigation is needed to narrow down the exact revision number, but I can tell one thing. This version of Marlin is nearly 3 years old!

* [First revision](https://github.com/MarlinFirmware/Marlin/commit/3e9cd334a4354478e04f663693ef8eaa8db7a94a)
* [Last revision](https://github.com/MarlinFirmware/Marlin/commit/b3ebb71704dcba61d3f1f2c7e5dcc306ff2fcb9c) - This is the revision I believe was used as the basis for the i3v 8" firmware.
* [Tree view](https://github.com/MarlinFirmware/Marlin/commits/590225b) - Shows view a few commits before.

Process:

    Fork Marlin
    git clone https://github.com/joshuabenuck/Marlin
    cd Marlin
    git checkout 1.0.x (may not be necessary)
    git checkout b3ebb71 (goes into detached head mode)
    git checkout -b i3v-orig
    cd Marlin
    copy c:\path\to\orig\* .
    git add *
    git commit -m "Copied over the original firmware.... yada yada"

Result: [Diff](https://github.com/joshuabenuck/Marlin/commit/219d2632939a423a9089b295a4d4a30bcf545ce2?diff=unified&w=1) showing the differences between the original Marlin base and the i3v firmware.

Notable differences:

* Thermistor table changes - 02/16/16 As I suspected, this was a manual modification. Received confirmation from MakerFarm: "The #6 thermistor was a custom thermistor table that was generated by one of our customers, it was more accurate then the stock table."
* TODO: Fill in more details.

#### Extruder replacement

Go from an extruder with printed parts to a direct drive [all metal extruder](http://www.makerfarm.com/index.php/extruders/bulldog-lite-extruder-for-1-75mm-filament.html). Steps should be set to 107.

To install the Bulldog Lite, I had to drill two extra holes in my X carriage and buy two one inch 3mm screws with hex ends. The current on the extruder stepper driver had to be increased to stop the motor from skipping steps (and 'tocking'). [This thread](http://3dprintboard.com/archive/index.php/t-14344.html) has some good advice for problems such as this.

[Post](http://forum.reprapdiscount.com/threads/various-carriages-for-bulldog-extruder-with-integrated-fan.1135/) with mounts for various hotends.

#### Print bed replacement

Go from a birch wood heated bed to an [aluminum one](http://www.makerfarm.com/index.php/heat-beds/aluminum-i3v-heat-bed-mounts.html).

Installation was fairly straightforward. The biggest time sink was having to redo the four screws on the aluminum bed as they don't have enough clearance if you mount them face up as is shown in the pegasus build instructions. They screws need to be oriented as in the original i3v instructions.

Note: I may need to sand the edges of the aluminum build plate. They are fairly sharp!

#### Z End Stop Replacement

Switch to an inductive sensor for the Z end stop in order to decrease how often the bed has to be releveled. Will require a firmware upgrade.

#### Hot end replacement

Go from a hexagon to an E3D v6. May need to print an adapter. Requires a firmware upgrade. Thermistor goes from 6 to 5.

E3D documentation stated to cut the thermistor sleeve to 35 mm each, but there was enough to do more. I ended up unnecessarily trimming the thermistor wires as a result. It works, but next time, I'll just split the sleeving in half.

I bought a wooden adapter for the E3D v6. This enabled me to install it with minimal printer modifications.

#### Print Cooling

A coworker of mine found an article that indicates the more cooling for a printer, the better the results.

## Prints

Things to print for which I already have a design.

* Fan shrouds to prevent breaking any more fan blades while adjusting the printer
* Adapter to allow the mounting of the E3D hotend (might not be needed)
* Replacement buttons in semi flex for my PocketPiGrrl

## Designs

Things that need to be designed before I can print them.

* Replacement design to hold the button PCB in place for the pi grrl
* Replacement peg for van sunglasses holder
* Replacement plastic shroud for KitchenAid food processor
* A self balancing robot case