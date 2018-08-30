# Installation
You just need to download and unzip the latest release available [here](https://github.com/jeraman/unnamed-02/releases). 

To run KeyStates, double click the file 'KeyStates.jar' available inside the KeyStates folder.

You can find a cheatsheet on how to use this prototype [here](https://github.com/jeraman/unnamed-02/wiki/Cheatsheet).

_PS: When running KeyStates on OS X 10.12, a security-related problem may show up to you. The problem happens because the code is not Apple-signed. To solve the issue, check [this link](http://osxdaily.com/2016/09/27/allow-apps-from-anywhere-macos-gatekeeper/)._

## Requirements 
This prototype requires OS X to work. So far, it has been tested only in OS X version 10.13.4.

Make sure you have Java JRE 1.8 before running this.

## Configuring the MIDI Keyboard
Before starting the configuration, make sure your USB MIDI keyboard works fine with your computer.

Once you connect the MIDI keyboard to your computer, you need to tell KeyStates what MIDI in port your keyboard uses.

You can do this by opening the file `data > config.txt`, and replacing the MIDI input port value. If you don't know what is the right port for your keyboard, you need to:
1. Change the MIDI in port value to 0 inside the file `data > config.txt`. Save the file; 
2. Run KeyStates;
3. Play any key in your keyboard;

If KeyStates reacts to your key press (eg. some blackboard variables are updated), that's it, you've found the right port! 

Otherwise, keep repeating steps 1, 2, and 3, increasingly replacing the MIDI in value from 0 to up to 5.