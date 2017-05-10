# Arduino Nano/Android Smartwatch
## Video
A video of the project in its final form can be found [here](https://www.youtube.com/watch?v=_27Q3IVbRkw).
## About
Using available off-the-shelf components and open-source software, I created a smartwatch for my final project for ECE387. The watch features a 0.96" OLED screen to display the time and any active notifications. Bluetooth communication is used to relay time and notifications from the phone to the watch itself, and the information is displayed on the OLED screen. A piezo element is used as a tap sensor, allowing the user to tap the device to clear away an active notification, and a separate piezo also features as a buzzer to send a small vibration and audible noise when a notification is received. The watch operates cordlessly by using a Li-Po battery and charger to power the system.

## Components Used
Arduino Nano  
0.96" OLED Screen (I2C communication)  
HC-06 Bluetooth Slave Module  
Piezo element  
Piezo buzzer  
3.7 V Lithium-Polymer Battery  
Adafruit LiPo Charger Module  

## State Diagram
The functioning of the watch can be best understood by examining its state diagram. 
![State Diagram](https://github.com/zaneshreve/ECE387Final/blob/master/Pics/StateDiagram.png)

The boolean variables timeRecd, notifRecd, and notifClrd are all flag variables that control the changing of states. The two functions displayTime() and displayNotification() determine what happens on the OLED screen. More about the code can be read about [here](https://github.com/zaneshreve/ece387final/wiki/code-development).