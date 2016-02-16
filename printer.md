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

* Thermistor table changes - At first I thought this must have come from another revision, but I haven't been able to find it. I now suspect it was a manual modification.
* TODO: Fill in more details.

#### Extruder replacement

Go from an extruder with printed parts to a direct drive [all metal extruder](http://www.makerfarm.com/index.php/extruders/bulldog-lite-extruder-for-1-75mm-filament.html). Steps should be set to 107.

#### Print bed replacement

Go from a birch wood heated bed to an [aluminum one](http://www.makerfarm.com/index.php/heat-beds/aluminum-i3v-heat-bed-mounts.html).

#### Z End Stop Replacement

Switch to an inductive sensor for the Z end stop in order to decrease how often the bed has to be releveled. Will require a firmware upgrade.

#### Hot end replacement

Go from a hexagon to an E3D v6. May need to print an adapter. Requires a firmware upgrade. Thermistor goes from 6 to 5.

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