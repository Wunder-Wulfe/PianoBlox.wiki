To use this software, download the latest executable from [releases](https://github.com/Wunder-Wulfe/PianoBlox/releases) section of the repo.

This article will go over the basics of the software.

------

<img width="788" height="431" alt="image" src="https://github.com/user-attachments/assets/29f86c1f-a9b9-499a-9e91-9599fccf2281" />

This is what you should see upon booting up the software.

Each row of buttons on the interface serves a different purpose.

------

# MIDI Device Selection
<img width="811" height="86" alt="image" src="https://github.com/user-attachments/assets/8bdb9295-0e14-46b4-b8cf-bac39fea418c" />

On the left, you will be able to select the MIDI Input device to use for the software. All connected MIDI Input devices should be listed. If you connect the device at a later moment, you may use the `Refresh` button to detect it.

-----

# Octave Transpose
<img width="798" height="96" alt="image" src="https://github.com/user-attachments/assets/cdeda6a4-7610-4177-9586-a1afc87e92ea" />

This panel allows you to adjust the octave setting of the software. Since there are a limited number of keys on the keyboard, you should select the octave setting which is most appropriate for the keyboard you are using.
Raising and lowering the octave will shift MIDI Input values up and down. Middle C (C4) is set by default to be around the center of the hotkey layout, allowing for a good amount of freedom in both directions, but if your device has a different Middle C note, you can use this adjustment.

Make sure that as many keys as possible are accessible after adjusting the octave. The pitch will usually be configurable in the piano systems implemented in games.

-----

# Enable Keyboard Presses
<img width="512" height="80" alt="image" src="https://github.com/user-attachments/assets/9eef7e46-ba4b-45eb-b55e-0c58157d44a3" />

By default, this setting will be disabled. You can toggle this setting to enable or disable the MIDI to virtual keyboard conversion. It will release any currently 'pressed' notes and keys if any happen to be stuck and prevent the device from typing or otherwise interacting with your computer. 

Make sure that either the PianoBlox window or the video-game window is focused when interacting with your MIDI keyboard if the option is enabled.

-----

# Keys Pressed
<img width="722" height="350" alt="image" src="https://github.com/user-attachments/assets/a87f33f5-5f67-44e7-875d-373725997a0e" />

This panel will display all of the currently pressed keys on the virtual keyboard (if enabled), as well as the MIDI Input that it is receiving.





