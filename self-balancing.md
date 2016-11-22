#### Self-balancing robot

I was inspired by [this](https://www.youtube.com/user/74Samy/videos) self balancing-robot that uses an rpi and camera to navigate autonomously.

[Blog](http://roboticssamy.blogspot.pt/) that details the algorithms used.

#### Motors / Controller / IMU

For a self-balancing robot, stepper motors seem to be the most common. Both the samy and the b-robot evo use them.

The small plastic geared motors I have will have to be used for a different project as will the Seeed Studio Motor Shield V2 as it only supports running one stepper motor.

For stepper control, one of Adafruit's motor shields will be used. Still trying to decide between a feather based one or an arduino based one.

The MPU6040 is the most commonly used gyro/accel combo. I'm going to try using the Adafruit (BNO055)[https://www.adafruit.com/product/2472] 9DOF breakout instead. It has some built-in sensor fusion that I'm hoping will prevent me from having to delve into Kalman filters, DCM (Direction Cosine Matrix), or their like.

#### PID tuning

TODO: Gather resources on how to best approach this.

#### Physical build

Will be based off of the (B-Robot EVO)[http://www.thingiverse.com/thing:1069256].

#### Power subsystem

A 12V lipo will provide the power to the motors. A separate battery will power the control electronics as that seems to be what is recommended by Adafruit. (Is using a single power supply why the B-Robot was facing so much noise on the I2C line?)

#### Camera

If using a raspberry pi camera, not sure if an older pi or a pi zero will be used in the build.

Pixycam will be the first deployed as it is already functional. This will only work for the object tracking use cases. For real time video remote control, the pixymon program will need to be understood in order to learn how to extract images and serve them over HTTP. See (pixymon source)[https://github.com/charmedlabs/pixy/tree/master/src/host/pixymon].

#### Other resources

* (GoPiGo's browser streaming example)[https://github.com/DexterInd/GoPiGo/blob/master/Software/Python/Examples/Browser_Streaming_Robot/camera_streamer.py]
* (DawnRobotics' raspberry_pi_camera_streamer)[https://bitbucket.org/DawnRobotics/raspberry_pi_camera_streamer] - Used by the above example
* [SO Post on parsing MJPEG](http://stackoverflow.com/questions/21702477/how-to-parse-mjpeg-http-stream-from-ip-camera) - Would be useful to put on my Pocket PiGrrl to produce a video enable remote control!
* [H.264 post](https://sidbala.com/h-264-is-magic/) - Provides some insight into video compression.

#### Remote control

What good is a robot without some way to control it remotely. The plan here is to use a Pocket PiGrrl over wifi to control / tune the robot.

The UI will be written in pygame using a custom menu framework which is better suited for the task than emulationstation was proving to be.

#### Remote control protocol

The B-Robot EVO uses a UDP protocol originally designed for digital music. TODO: Add links...

#### Feature wish list

* Able to stand on its own if it falls down
* Remotely controllable w/ video feed
* Follow a colored object around a room
* Read and follow signs (either using pixycam's color coded system or custom opencv code)
* Basic obstacle avoidance via a sonar sensor
* Voice control w/ audible responses?
* Battery sensor to warn when the battery is getting low

#### Wheeled Robot

While trying to build a wheeled robot, I ran into a few unexpected surprises.

* The Pixy cannot get enough current when running off of the arduino's ICSP cable and running the pan / tilt mount. It goes kinda crazy. I have to power it over USB to get it to work.
* My Seeed Studio Motor Shield V2 uses pins D8-13, most of which are taken by the ICSP header needed by the Pixy!

Back to the drawing board. Looks like I'll have to get the feather working sooner than I thought!
