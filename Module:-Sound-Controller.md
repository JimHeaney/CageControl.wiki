# Summary

The Sound Controller is a device that can play audio queues based on the current match state.

# Operating Principle

The Sound Controller is broken into 3 main parts; playback, control, and amplifier.

The playback section is where the sound originates from. The Central Controller sends match state updates to the Sound Controller, where the microcontroller triggers a VS1053 IC to play back MP3 files from an attached SD card. The Sound Controller will attempt to play an audio file for every possible match event or state. If there is no MP3 file in the SD card associated with this event, then the sound simply does not play (e.g. if there is no "tapout.mp3" file, no sound plays when someone taps out). This makes it so that there is no configuration needed on the Sound Controller, and the desired audio queues can be enabled and disabled simply by loading the properly named MP3s onto the SD card. The Central Controller can also send a command that requires the Sound Controller to respond once an audio queue is done, so that other functions can be held until after the audio completes (e.g. if "prefight.mp3" is present, this audio file will play in its entirety when the match is triggered to start, but the countdown will not start until the audio file finishes). By default, though, the Sound Controller will just play the requested sound and return to idle when done. At this point, the audio signal can be output via a 3.5mm line out on the Sound Controller. If the Sound Controller is being used with an external mixer or powered speaker system this is the extent of the components that will be used. 

For simpler and/or smaller implementations of sound systems, the next two parts will be used. The first is the control portion, where the audio from the VS1053 can be manipulated. Using a MAX5486, the intensity and balance of the output sound can be modified. This is done through a simple 5-button, 5-LED interface. The first 2 buttons are volume up and volume down controls, with the output volume being displayed on the LEDs. If the MODE button is pressed, the LEDs will change color to indicate that the system is now in balance mode. In balance mode, the buttons that used to control volume now control the left-right channel balance. This allows for independent volume control of the 2 speakers connected to the Sound Controller. Pressing the MODE button again returns to volume control. Next to the volume control buttons is a MUTE button, which when pressed, sets the output of the MAX 5486 to -90dB. Pressing it again returns to the previous volume settings. The last button is a LOCK button, which when pressed, disables the rest of the interface. This electrically disconnects the buttons and LEDs from the MAX5486, preventing any accidental changes to settings. when locked, the system lights all the LEDs solid red to indicate the state. Pressing the LOCK button again re-enables the interface, and returns the LEDs to their previous color/mode.

The output of the MAX5486 then goes to the third part of the Sound Controller, the amplifier. The MAX5486 only produces line-level audio, so this stage amplifies is to allow for the direct connection of small speakers. A PAM8406 IC is used to provide 2 5W speaker outputs. To ensure smooth operation and no interference with other components, the PAM8406 has its own linear regulator separate from the power rail of the rest of the system. Running 2-ohm speakers at full power through the PAM8406 may overwhelm the standard power interface from the Central Controller, so a secondary power supply can be connected to the Sound Controller through a standard barrel jack. A toggle switch on the back of the Sound Controller allows a selection between the internal LDO and the external power source. The PAM8406 can operate as either a Class AB or Class D amplifier, and a switch on the PCB allows for the selection between the two, based on the operating conditions. 

Mechanically, the Sound Controller is enclosed in a 2-piece 3D printed enclosure. 

# Development Status

The Sound Controller board's hardware design is complete as of August 2022, and will be tested as part of the first batch of modules ordered.

# Images

<p align="center">
  <img src="https://user-images.githubusercontent.com/20119374/186504691-6b4e425a-7073-414d-b9ef-bfd09c8797b6.png">
</p