# Summary

The Button Box is a module that allows competitors to indicate they are ready to fight, as well as to tapout of their fight. The button box also serves as a secondary visual indicator in addition to in-cage lights, changing colors to indicate critical match info. 

# Operating Principle
 
This is one of the few modules with 2-way communication; the Button Box must relay button presses to the Central Controller, and the central controller must relay match state to the Button Box. To achieve this, the Central Controller will send the match state to the Button Box on every cycle of the code, and the Button Box will respond with the button state to acknowledge. 

The Button Box is, as the name implies, a box with a button on it. Choosing the right button for this application was a pain point in NHRL's development. Traditional mechanical buttons end up with a lot of slop in them, that on a hard hit, will result in an errant button press. To solve this, more expensive and vibration-proof industrial control buttons were used. For this system, though, the decision was made instead to opt for a solid-state piezoelectric button. In addition to being immune to vibration, this style of button has a much longer operating life and is significantly smaller, allowing for tighter integration. A large (30mm) piezo button was chosen which also has an RGB indicator built in allowing for match information to be shown to competitors without increasing the overall part count. 

The Button Box is enclosed in a simple 3D printed enclosure, made of a top and bottom piece fastened with 4 bolts. 2 of these bolts go straight into threaded inserts in the bottom, while the other 2 go into standoffs which then sandwich the PCB to the bottom piece. There are 3 different styles of bottom pieces allowing for different means of mounting the Button Box. The first is a simple smooth back, which can be adhesively attached to surfaces or held in the hand. The second has 2 multi-pole neodymium magnets attached in recessed pockets, allowing the Button Box to be affixed to a metal surface semi-permanently. The third has 2 through bolts designed to attach to T nuts, for mounting on an aluminum extrusion or similar. 

# Development Status

The initial iterations of both the electronics and mechanical assembly are complete. Test units will be ordered as part of the Generation 1 testing.

# Images

<p align="center">
  <img width="444" src="https://user-images.githubusercontent.com/20119374/186494245-029586a2-c1fe-4a85-8d46-8e931470e301.png">
  <img width="444" src="https://user-images.githubusercontent.com/20119374/186494290-a8d43283-8b35-41b9-bc64-f176f7e799c6.png">
  <img width="444" src="https://user-images.githubusercontent.com/20119374/186494605-192652fd-264c-4fd3-be0c-750d0bc36bfb.png">
  <img width="444" src="https://user-images.githubusercontent.com/20119374/186494607-20ec921f-7fbb-4edd-98b7-381a0535c0fa.png">
</p
