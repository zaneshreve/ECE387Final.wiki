# Project Evolution

The project that was originally envisioned and the project that I ended up with are two drastically different things, and this can be attributed to a number of things.

Firstly, the original goal was to implement the watch on a small form factor, using the Arduino Nano and a Li-Po battery for as small a system as possible. However, all testing was done on an Arduino Uno powered by computer USB. This was done for the purpose of convenience, and the fact that the Nano clones I possess can't be programmed directly with the Arduino software (they require an Arduino Uno to be used as a programmer). So most of the testing was done on the Uno, and it wasn't until the project was working and finalized that I decided to upload the code to a Nano.

The code was successfully uploaded to a Nano, and worked when powered via USB. Issues began to arise when I attempted to power the system using the Li-Po battery. Though the Li-Po was rated at 3.7 V and provided 4.1 V when measured with a meter, it proved insufficient at powering both the Bluetooth module and the OLED screen. Thinking this was just an issue with the battery not being fully charged, I hooked up the battery to charge, took out a soldering iron, and began to solder the components to the Nano, using small, thin wires to ensure a tight form factor. When this was accomplished, the charged Li-Po still would not power the Nano properly. Even worse, when I hooked up the Nano to USB power, neither the Bluetooth module nor the OLED screen worked, though the Nano's power on light did light up. 

Thinking I had burned up my components, I desoldered everything from the Nano and hooked up the modules to my Uno once more. Thankfully, I was able to get the project functioning back the way it was supposed to. In this way, I failed my original expectation of having a small form factor that could actually be worn as a watch. Though the system works, it is not really embedded in any way. 

The finished product is shown here on the Uno:  

![Finished Project](https://github.com/zaneshreve/ECE387Final/blob/master/Pics/IMG_20170509_214931977.jpg)