# Summary

To enable the connection of limitless modules without the need to have limitless modules on the Controller Core, this daisy-chainable connection hub can be attached to expand the number of modules that can be connected to the system. This hub also serves as the central power distributor for a system. 

# Operating Principle

There are 8 DB9 connectors on the Hub for attaching other modules to. These are all electrically identical to one another, connecting to the power rail, ground rail, and RS485 connection. There is also a set of screw terminals to allow the attachment of a power supply to the Hub. This power supply must be sufficient to provide 12v at up to 4.5A to each of the 8 modules attached to the hub. The first Hub in a daisy chain is also responsible for supplying power to the Controller Core. 

To attach the Hubs to each other and the Controller Core, there are 2 DB15 connectors that serve as an input and output. In addition to being mechanically incompatible with the DB9 connectors used throughout the rest of this project, the additional pins in the DB15 allow for additional logical control signals to be passed between the Central Controller and the Hubs, to help the Hubs understand where they are in the system and what special tasks it must therefore perform. 

As mentioned before, the first Hub in the daisy chain must also provide power to the Central Controller. To achieve this, the Central Controller sends a logical high through an specified pin in the DB15 connector, whereas the DB15 output from Hubs sends a logical low. This logical signal is used to close or open a transistor that allow the power to flow from the hub to the Central Controller. In theory, this same approach can be used to designate a "Light Duty" Hub, that is not using any devices that require significant power. In this scenario, the Light Duty Hub can request power from the proceeding Hub, as if it were the Central Controller, reducing the overall wiring complexity of the system. There is no feasible way to automatically detect this, so it is up to the end-user to manually solder jumpers in place to designate a Hub as Light Duty.

The second 

# Development Status

# Images