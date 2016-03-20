### Introduction

The Bus Pirate is a tool that can be used to speak several common serial protocols. I have a [v3 or v3.5](https://www.sparkfun.com/products/retired/9544) from Spark Fun. The product page doesn't specify the version. It is notable in that the [wires are reversed](https://antibore.wordpress.com/2011/06/22/quick-reference-for-sparkfun-bus-pirate-cable/) from those used in many other builds. This appears to have [been corrected](https://www.sparkfun.com/products/12942) in the latest version (note that the notch is on the other side of the connector now).

This puts owners of the older version is a bit of a confusing spot as SparkFun has a [great intro tutorial](https://learn.sparkfun.com/tutorials/bus-pirate-v36a-hookup-guide?utm_source=ProdPg&utm_medium=Button&utm_campaign=BPirate&_ga=1.238987395.288827133.1458083445) on v3.6a. Unfortunately, that means the nifty cabling diagram has to be largely ignored. Inlined is an older cabling diagram which does the job well enough.

![Bus Pirate v3 Pinout](https://antibore.files.wordpress.com/2011/06/buspirate.png?w=595)
![Bus Pirate v3 Pinout](http://dangerousprototypes.com/docs/images/e/ee/Sparkfun-cable.png)

[Official page](http://dangerousprototypes.com/docs/Common_Bus_Pirate_cable_pinouts) for pin outs.

### Tutorials

* [SparkFun Tutorial](https://learn.sparkfun.com/tutorials/bus-pirate-v36a-hookup-guide?utm_source=ProdPg&utm_medium=Button&utm_campaign=BPirate&_ga=1.238987395.288827133.1458083445)
* [Bus Pirate 101](http://dangerousprototypes.com/docs/Bus_Pirate_101_tutorial)
* [Bus Pirate 102](http://dangerousprototypes.com/docs/Bus_Pirate_102_tutorial)
* [Bus Pirate Manual](http://dangerousprototypes.com/bus-pirate-manual/)

### In Depth Explanations

* [Open Drain Outputs](http://hackaday.com/2009/07/01/mixed-voltage-interfacing-with-the-bus-pirate/)
* [Pull-up Resistors](http://dangerousprototypes.com/docs/Practical_guide_to_Bus_Pirate_pull-up_resistors)

### Use

My current use of this is to talk to an IR module from a Tessel v1.

Notes:

* It talks over [SPI](https://tessel.io/docs/hardwareAPI#SPI) which means I need to connect Power, Ground, SCK, MISO, and MOSI.
* Do NOT choose the Open Drain output type! It can go up to 5v and fry the device! Choose Normal (it is NOT the default)!