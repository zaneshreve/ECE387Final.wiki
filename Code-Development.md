# The Code

The code for this project was written in two different languages, in two different environments, for two different pieces of hardware. The Android application was written in Java in the Android Studio free software, and was developed thanks largely to the guides and documentation of the Android Developers API website. The Java language and the Android application framework is largely outside of the scope of this class, though. The design for the actual embedded system to be implemented was done in the Arduino environment. 

It is worth noting that nearly all of the testing was implemented on an Arduino Uno, despite the plans to make the final project on a Nano. This decision is highlighted [here](https://github.com/zaneshreve/ECE387Final/wiki/Project-Evolution).

To begin with, the code was simply a Bluetooth communicator. Once I had developed the Android app and could send Bluetooth messages, my focus on the Arduino side was to listen to these messages and ensure that they were being handled properly. As has been mentioned elsewhere on this wiki, SoftwareSerial was used to simulate a Serial port for communication with the HC-06 Bluetooth module. Using SoftwareSerial allowed me to keep the Arduino's built-in Serial port available for Serial monitor debugging. 

Once I was able to receive Bluetooth messages as desired, I focused on getting the touch sensor (piezo element) to work properly with an interrupt. Though it took a few iterations and playing around with the placement of lines of code, I was able to get the interrupt working on the rising edge of the piezo element. This was a neat touch that allows the watch to have a tap-to-clear function, something common among actual smartwatches on the market. 

The development for the code went admittedly stagnant for a while as I awaited the shipment of my OLED screen. Without the screen, I was using the Serial monitor to receive messages, but the code was sloppy and thrown together. Once the screen arrived, I worked outside of the the SmartWatch code to test the screen and learn how to work with the library. Once this was accomplished, it was time to add everything together.

## State Machine Model
It was clear to me from this class that the most effective way to organize the code was via a state machine, so I drew up a diagram describing the changes to and from states. The diagram can be seen below.
![State Diagram](https://github.com/zaneshreve/ECE387Final/blob/master/Pics/StateDiagram.png)  
The variables timeRecd, notifRecd, and notifClrd are all booleans and act as flags to trigger the state transitions. When a message is received via Bluetooth, one of these flags is set high. If the message is a time value, showing the system time, then timeRecd is set high. If the message was a new notification, then notifRecd is set high. This flag remains high until the notification has been displayed. Clearing the notification amounts to tapping the piezo element, triggering the interrupt's ISR. Inside of this ISR, the notifClrd flag is set high. 

Inside of the states, the displayTime() and displayNotification() methods are called. These operate on the OLED screen, wiping the screen of its current display, setting the message to display (String variables received from the Android app via the Bluetooth module), and flashing that message onto the screen. Once a state was entered and its method called, the flags that led to that state being entered were set low, to avoid the state machine from being stuck in a single state.


## Libraries Used

As mentioned elsewhere in this wiki, I made use of Adafruit's library for the OLED screen. This library is called Adafruit_SSD1306. Also needing to be included to allow the usage of this library was Adafruit_GFX. Arduino's built-in Wire and SPI libraries were needed as well in order for the Adafruit_SSD1306 library to function.

This library allowed me to interface with the OLED screen using such simple commands as display.write() and display.clear(). The only tricky parts of this library were the need to call display.display() after every change of what should appear on the screen. This made it confusing at first when what I expected to show up wasn't showing up. However, ironing out that little detail allowed me to use the library to show the messages I needed to, as well as to be able to control the size and screen position of the text.

I also made use of SoftwareSerial, one of Arduino's built-in libraries. The purpose of this library was to allow the Bluetooth module to act on a pair of pins that were free of pins 0 and 1, to allow for Serial monitor debugging and interfacing. While most of this occurred early on in the project, SoftwareSerial was maintained for its speed and reliability.