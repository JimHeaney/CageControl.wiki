# Summary

The Alphanumeric Display Controller (ANDC) is a module that allows for the integration of 16 segment displays to the Cage Control system, enabling the display of arbitrary text strings (bot names, match information, etc.)

# Operating Principle

16-segment display drivers are usually component-dense or very expensive to implement, both not ideal scenarios for this project. Therefore, the decision was made to develop this module around use with the Venator Technologies 16-Segment Module. The ANDC simply serves as an interface between Cage Control and the Venator Modules. This keeps costs and part counts down, while still keeping the core goal of being open source, since the Venator Modules are open source and licensed under the same license as Cage Control. Using the Venator modules also gives an advantage in that they can be chained infinitely to a single ANDC, allowing for more customizability depending on the desired implementation.

# Development Status

# Images