# Price Target

The target price for an all-include system is less than $500, and the close to $300 I can get it, the better. The issue is that right now, the electronics market is still in complete disarray. For instance, I will probably use the ATSAMD21G for the first major version of this project, which can be found for $15 online. If I had my freedom to choose, though, I'd opt for an MIMXRT1062 (the microcontroller at the heart of a Teensy) instead. This'd allow for 8 modules instead of 4-5, and provide dozens of additional features and pins that the ATSAM doesn't have. All this, and it is only $3. 

So, revision 1 may end up more expensive than potential future revisions. Who knows how long this price issue is going to last, though. 

# Communication & Interface Standard

All modules will connect to the central controller with a standard connection. These connectors should be position-agnostic, so whatever wiring orientation is most convenient based on the physical cage can be implemented. The connectors will need to carry a serial data connection of some sort, in addition to power.

My original thought when brainstorming was to use RS485 to connect all the modules. It is cheap and easy to implement and provides plenty of interference tolerance for long wire runs. The issue, however, is the limited number of hardware serial peripherals on most microcontrollers. (most easy implementations of) RS485 are 1:1 communication standards, so I'd need 1 RS485 IC for each module talking to the host, and each of those needs to connect to 1 UART port on the microcontroller. Many low-cost microcontrollers only have 1 UART interface, and it is extremely rare to see microcontrollers at the hobbyist level with more than 6-8. Normally the solution for this is to make more serial interfaces using a software serial implementation, but in such a timing-critical application like this, I don't want to introduce too much blocking code. 

So, there are 3 easy ways to go about this that I see. The first is to say screw it, optimize the crap out of the data packet size going between modules, and just deal with the minor delay introduced by software serial. Software serial would easily work at 9600 baud, so keeping messages between devices to under 32 bytes would limit the delay to around 3 milliseconds at worst. The second option is to just limit the number of modules to be equal to or less than the number of hardware serial ports on the microcontroller selected. If I have to go with the SAMD21 (see above section on pricing for the downsides), I would have to limit the number of modules to just 6, maybe less if I need to use i2C or SPI (which is likely), since they share pins. The third option I've toyed with is something I'm nicknaming SP485. Basically, it'd operate the entire system as a shared bus for all RS485 connections, and then the microcontroller would use a Slave Select pin, as you would in SPI, to signify who it is trying to talk to. With a Maxim MAX485 IC (the likely candidate for 485 implementations), this'd allow for over 100 modules on the system, while only using 1 hardware serial interface on the main microcontroller. 

Between these 3 implementations, the most straightforward approach is just to limit the number of modules on a cage. If I integrate the controller into another device on the cage, that'd leave just 3 critical devices that need to be interfaced with the central controller, out of a realistic 5 that the ATSAM can support. That'd leave 2 spots for expansion (lights+sound controller, and something else in the future?). I cannot think of a ton of other devices I'd be implementing for this system so leaving just 1 expansion does not seem like the end of the world. Plus worst-case scenario, I can always use that 1 expansion for an expansion handler, that just reads the state of things from the central controller and relays that to 5 new serial interfaces. 

# Module: Core Controller

The core controller is the heart of this project. It is what all other components connect to, and handles all high-level communication between different components as well as any communication to the 'outside world' (bracket software, other secondary systems, computers, etc.). 

To save a SERCOM port, it may be worth considering integrating this component into another module on the cage. The two candidates in my mind are the in-cage screen, and the referee controls. While I imagine every event would run 1 of each of these modules, it is also possible they wouldn't if they already have their own implementation that they prefer. Therefore, I am leaning towards "integrating" it with the in-cage screen, but it is still a functionally independent module. The driver circuitry for the screen is then baked into the core controller, and the screen gets a unique raw-IO connector instead. This'd save on costs, allow for events to not use the screen, and also allow for the screens to be infinitely chained if you want one outside the cage and one inside, or perhaps one in each corner of the cage. The SERCOM no longer used for the screen can now be saved for further future expansion boards. 

## High-Level Features & Requirements:

Components should be chosen that are both hand-solderable and machine-assembled
* Low volume of these will be needed, it may not be economical to send them off for assembly
* Where possible, avoid leadless packages and very small passives
* Where possible, use components from the JLC assembly library to allow for easy ordering of assembled boards
* Boards should be single-sided and require no fancy features or considerations
* The total number of discrete PCBs should be minimized to keep costs down (e.g. try to make the button box with 1 PCB instead of NHRL's 4)

Use an embedded microcontroller for the core of the project
* Must be something well-known in the hobbyist communities, well documented, and in stock
* Needs a lot of serial peripheral interfaces for connecting to modules
* ATSAMD21 is probably the best option

External Communication to other systems via ethernet
* achieved using RJ-45 and W5500 IC
* will require an SPI bus

Settings configured through a simple, universal interface
* USB would be a nice one to use for this if it doesn't take up a SERCOM on the microcontroller
* SD card is another good option for this since there already needs to be an SPI interface

Interface to other modules through a standard connector
* DE-9 or similar is the best choice for this
* Send 12v to each module, let them self-regulate
* have one pin act as an address, established by sending an analog voltage from the slave device using a resistor divider 
* 2 pins used for communication via a differential pair implementation
* Primary candidate for communications; RS485 (use MAX485 IC)

Onboard debug display
* Have a simple 7-seg display that can be used to show basic information for debugging and error correction

Power distribution
* All power enters the system through this module

General I/O
* Any unused pins on the microcontroller should be broken out to a standard connector as general I/O

## Component Selection

* Microcontroller: ATSAMD21, identical to the one used by Arduino and Adafruit
* RS485 Transceiver: Maxim MAX485
* Connector: Generic DE-9
* Ethernet: Wiznet W5500
* USB: (Integrated Controller) plus USB-C Port
* Voltage Regulation: Texas Instruments TPS563201 (3A Max)
* Power Input: Pluggable Terminal Block
* Diagnostic Display Driver: 74HC595 + Independent Segments

For components relating to driving the screens (if that is to be integrated with the controller directly) see the section about the in-cage screen below. 


# Module: Lights and Sounds Controller

Originally, these settings were going to be part of the central controller. However, many events may not want such features so I've moved them to be their own module for now. This module will allow for control of in-cage lights, as well as the ability to trigger audio queues based on match state. From a practical standpoint, this may be a module that will be forced to breach the power requirements of the rest of the system. Designing the standard connector to be rated enough to handle running these lights will just drive up costs for other parts of the system. 

Control in-cage lighting
* Support 3x white lights with independent PWM dimming. 2-3A max per channel.
* Support 6 channels of RGB with independent PWM dimming. 2-3A max per channel. 
* Probably uses too many PWM pins for a single microcontroller to handle. Maybe worth looking into an LED engine of some sort, or an SPI PWM expander

Sound output
* Support the ability to play standard sounds based on cage events from an integrated SD card
* Provide a standard, universal output (3.5mm or similar)
* Include an amp for driving basic speakers
* Must be controllable over SPI so another SECOM is not tied up
* Look into the IC that Adafruit uses for their MP3 playback board to accomplish this.
    * Either the VS1000 (Trigger IC, USB loaded) or the VS1053B (SPI IC, SD loaded)

# Module: Button Box

The button boxes are the simplest component of the entire assembly. Each one should be composed of just a basic microcontroller, a button, and RGB lights.

## High-Level Features & Requirements:

Provide an interface button for competitors
* This button is both the tapout and ready indicator
* Use industrial control buttons that are resistant to vibrations and have a long, heavy actuation
* If generic off-the-shelf buttons are used, add debounce circuitry
* Preferably use integrated buttons without independent contact blocks to reduce size. 
* Button should be large and prominent, but not easy to mis-press. 
* Single button must be momentary. If using latching, 2 buttons are needed. 

Provide a light-up indicator of the current status
* Indicates color of the corner (red or blue side), if you are ready, and if you have tapped out
* Can be achieved with a single RGB LED
* Preferably a light-up button or similar instead

Have a switch for changing which corner the button box expresses
* Switch changes the resistor divider exposed to the DE-9
* Switch is also read by the microcontroller to determine which color to show 
* Switch is only read/used upon power-up, otherwise it is ignored by both the controller and the box's MCU.

Considerations for mechanical systems
* Box should be as small as possible; reduces interference with the event by obstructing the cage
* Should have considerations for being mounted multiple ways, depending on cage design
* Box should be invertible so that wires can come out top or bottom

# Referee Controls

The referee control is another simple component of the system that provides a handful of buttons to declare match state (tapout, knockout, start/stop match, etc.) as well as some diagnostic and system health information.

## High-Level Features & Requirements:

Buttons for match control;
* Match Start
* Match Stop
* Red Tapout
* Red Knockout
* Blue Tapout
* Blue Knockout

A small 7-segment display
* shows match time as a secondary/backup in case the in-cage screen fails
* if using Challonge or similar, it shows the fight number before the match starts

Numerical Keypad
* used to manually enter a match number to align with Challonge or similar

1602LCD to show match information
* If running a Challonge or similar match, this screen shows what competitor should be in what corner

# In-Cage Screen

The in-cage screen allows competitors to see the match clock at a glance. There's no other pressing information displayed inside the cage, everything else can be handled by accent lighting and verbal calls from the referee. 

External Power Input
* Depending on the screen size, expecting power to run through the DE9 may be too much
* As a compromise, consider making it so that power is not passed beyond the first screen, just data. 

Large 7-Segment Displays
* 3 large, red, 7-segment displays are used inside the cage to show match time
* Software dimmable to adjust for different lighting conditions

