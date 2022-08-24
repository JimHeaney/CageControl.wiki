# Summary

The General IO module is an optional add-on that allows for the integration of other electrical devices into the system, without the need for a purpose-built module. There are 8 sets of IO on this board that can be user-programmed to output signals based on current match states or events. 

# Working Principle

Each of the 8 IO is controlled by a DPDT relay. The first half of this relay provides a set of "dry" contacts, which can be used to electrically connect and disconnect any other device, at voltages theoretically up to 250VAC or 220VDC, although a more practical limit would be about 30V. The second half of the relay is used for "wet" contacts, that can provide up to 1 amp of current at a user-defined voltage. This power source is provided through a barrel jack on the rear of the device. A 1A USB-A port is also present on the device, either to provide power to Arduinos and similar that may be interfacing with the General IO module, or to connect to the barrel jack to allow the General IO module to operate without the need for an external power supply. All connections to the General IO board (with the exception of the barrel jack) are mechanically keyed, dual-screw-locking connections. Each IO has an LED indicator to show if it is on or off, as well as a manual test button that disconnects the control signal and forces the IO to be on. This is a latching button, allowing for testing without someone constantly being hands-on with the module. 

The module itself does not do any logical interpretation of the match state. The central controller will just send signals to the General IO board telling it which IO should be on or off. This decreases the complexity of the General IO board and allows the end-user to program the General IO board through the same interface that they use to configure everything else in the central controller.

# Images
![image](https://user-images.githubusercontent.com/20119374/186443486-09d2af43-6342-4b3f-95b5-05cb708fe381.png)
