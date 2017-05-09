# The Code

The code for this project was written in two different languages, in two different environments, for two different pieces of hardware. The Android application was written in Java in the Android Studio free software, and was developed thanks largely to the guides and documentation of the Android Developers API website. The Java language and the Android application framework is largely outside of the scope of this class, though. The design for the actual embedded system to be implemented was done in the Arduino environment. 

It is worth noting that nearly all of the testing was implemented on an Arduino Uno, despite the plans to make the final project on a Nano. This decision is highlighted [here](https://github.com/zaneshreve/ECE387Final/wiki/Project-Evolution).

To begin with, the code was simply a Bluetooth communicator. Once I had developed the Android app and could send Bluetooth messages, my focus on the Arduino side was to listen to these messages and ensure that they were being handled properly. As has been mentioned elsewhere on this wiki, SoftwareSerial was used to simulate a Serial port for communication with the HC-06 Bluetooth module. Using SoftwareSerial allowed me to keep the Arduino's built-in Serial port available for Serial monitor debugging. 

## Libraries Used