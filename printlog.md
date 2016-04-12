#### Current Slicer Settings

* Version 15.01 (really wish it didn't install new copies alongside the old ones!)
* Layer height 0.3
* Shell thickness 0.8
* Retraction enabled
* Bottom / Top thickness 0.8
* Fill Density 10%
* Print speed 60 mm/s
* Printing temperature 198 degrees
* Bed temperature 70 degrees
* Filament diameter 1.62
* Flow 100%

Advanced settings:

* Nozzle size 0.4
* Retraction speed 15 mm/s
* Distance 1.5 mm (E3D website suggests that direct drive all metal hotends shouldn't need more than 0.5 - 1.0 mm retraction and that bowden systems should keep it under 2.0 mm. This needs to be adjusted down!)
* Initial layer thickness 0.0mm (changed from 0.2 on 02/17/16)
* Initial layer line width 100%
* Travel speed 100 mm/s
* Bottom layer speed 20 mm/s
* Minimum layer time 5 seconds

#### Next time (aka todo list)

* Start Kitchen Aid repair project
* Design replacement pin for van sun glasses holder
* Print replacement pi grrl top plate
* Print in semi-flex

### 04/11/16
* It's been a while since the last update.
* Have printed boxes in natural PLA at 195. Seems to be the best temp. Much lower and the filament strips.
* E3D v6 has been installed. Initial install led to some wiggling of the print head.
* Ended up designing a small spacer to fill the gap and eliminate the wiggle. Wish I had recorded which one fit.
* Bulldog extruder also installed. Required drilling two holes in the x carriage.
* This setup doesn't have a print cooling fan. I'm not sure how to mount one.
* 80mm box printed at 0.8 shell thickness and 0.8 bottom/top thickness. 60 mm/s, 195 c, 70 c bed, 1.72 mm filament diameter (natural pla)

### 02/27/16

* Printing a replacement disc for a shooter on a robot my kids have. First prints were 0.5 mm which made a surprising impact on the frequency of jams. Printing 1 mm larger seems to have helped.
* Having a lot of blobbing on layer changes. Experimenting with disabling retraction and using a 0.2 mm instead of a 0.3 mm layer height which seems to help. Just read a note in Cura that says that on an Ultimaker the largest layer height they recommend is 0.25 mm and that it is consider to be low quality. Looks like my default of 0.3 mm is behind the times!

### 02/19/16

* Shed started at 9 degrees. Have a small heater running to help prevent further drops in temp.
* Firmware successfully upgraded to latest 1.0.x code!
* Print quality using new firmware is about the same. Still has blobbing along the Z axis. Going to attempt to use the default acceleration values from Marlin instead of the custom ones in the i3v firmware.
* Changing the acceleration values did not help. Had to tweak the Marlin ones to even get the z axis to move.
* The LCD output was corrupted part way through the last print. Could that have anything to do with the different acceleration values? That seems hard to believe.
* Next step, change the acceleration values back and print a mount for the bulldog lite that will work with the E3D hotend.

#### 02/18/16

* Shed is at 8 degrees
* Changed filament diameter to 1.60 from 1.62. Blobbing increased.
* Decreased temp from 198 to 196, believe drooping decreased.
* Corners are still too thick.
* Printing with a 150% extrusion width for the first layer resulted in much stronger bed adhesion and a smoother bottom layer.
* Printing with a 1.64 mm filament diameter resulted in less blobbing.
* Printing with Cura 15.04.4 instead of 15.01 resulted in negligible improvements. Left default travel speed of 150mm with no ill effects observed. 

#### 02/17/16

* Shed is at 13 degrees
* No retraction issues when reducing to 0.5mm!
* A little blobbing / drooping when printing pyramid.

#### 02/16/16

* Upgraded print bed from birch wood to aluminum.
* Leveled the bed after the upgrade.
* Shed is 13 degrees Celsius.
* Printed fan shroud at 198 degrees Celsius w/ 70 degree bed temp.
* Used zip ties to secure the printed fan shroud as the screws were not long enough. Luckily, the bottom two screw holes were unused. This should prevent future fan blade breaks.
* Printed a second fan shroud (May want to lower the z height just a bit across the bed)
