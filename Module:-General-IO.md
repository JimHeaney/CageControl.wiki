# Summary

The General IO module is an optional add-on that allows for the integration of other electrical devices into the system, without the need for a purpose-built module. There are 8 sets of IO on this board that can be user-programmed to output signals based on current match states or events. 

# Operating Principle

Each of the 8 IO is controlled by a DPDT relay. The first half of this relay provides a set of "dry" contacts, which can be used to electrically connect and disconnect any other device, at voltages theoretically up to 250VAC or 220VDC, although a more practical limit would be about 30V. The second half of the relay is used for "wet" contacts, that can provide up to 1 amp of current at a user-defined voltage. This power source is provided through a barrel jack on the rear of the device. A 1A USB-A port is also present on the device, either to provide power to Arduinos and similar that may be interfacing with the General IO module, or to connect to the barrel jack to allow the General IO module to operate without the need for an external power supply. Each IO has an LED indicator to show if it is on or off, as well as a manual test button that disconnects the control signal and forces the IO to be on. This is a latching button, allowing for testing without someone constantly being hands-on with the module. 

The module itself does not do any logical interpretation of the match state. The central controller will just send signals to the General IO board telling it which IO should be on or off. This decreases the complexity of the General IO board and allows the end-user to program the General IO board through the same interface that they use to configure everything else in the central controller. If more than 8 IO is needed, there is an address selector switch on the General IO module, which allows for 2 modules with 2 different sets of IO to operate on the same system. The address switch is only read on startup so that IO functionality doesn't suddenly change mid-match if a hard hit shakes the switch. In addition, multiple modules with the same address can exist on the same system, to have multiple parallel, identically-operating IO if needed.

The General IO module is enclosed in a simple 3D printed case with a translucent top, to allow the LEDs to shine through. The two halves of the case are secured with 2 bolts that go through the PCB. These bolts are then captured by nuts embedded in the bottom case. To rigidly mount the General IO module somewhere, longer bolts can be used that'd expose threads out of the bottom of the case. If rigid mounting is not required, there are also rubber feet on the bottom of the General IO module. All connections to the General IO board (with the exception of the barrel jack) are mechanically keyed, dual-screw-locking connections.

# Development Status

The General IO board's hardware design is complete as of August 2022, and will be tested as part of the first batch of modules ordered. 

# Images

<p align="center">
  <img width="444" src="https://user-images.githubusercontent.com/20119374/186495337-7d43619b-4ad2-4070-bdc6-22d370d08269.png">
  <img width="444" src="https://user-images.githubusercontent.com/20119374/186495340-f2c27598-1f81-4fc9-a318-a76590c8b0e2.png">
</p
