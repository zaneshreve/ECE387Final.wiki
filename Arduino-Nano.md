# The Microcontroller

![Arduino Nano](https://github.com/zaneshreve/ECE387Final/blob/master/Pics/arduino%20nano_03.jpg)

An Arduino Nano clone was used as the microcontroller for this project, due to its small size, ability to easily interface with all required components, and my own familiarity with the Arduino platform.

## Inputs & Outputs

The Nano features just as many input and output pins as the Arduino Uno (they are both based on the same microcontroller chip, the ATMEGA328, after all). For this project, two digital output pins were used to connect to the HC-06 Bluetooth module. As detailed in the code section of this wiki, these outputs utilized Arduino's SoftwareSerial library in order to simulate the serial communication used by the HC-06. 

Another digital pin was used to connect the piezo element, and this pin was configured as an input. This allowed the piezo to act as a "switch", sending the pin high whenever it was tapped. This same pin was also used as an output to send a small buzz to the piezo element using Arduino's tone() function. Though this practice of using the same pin as an input and output without declaring it as such is not recommended, it allowed me to implement the system in a more convenient way.

Two more output pins were used to connect to the OLED display, which communicates over the I2C protocol. Because the Nano does not feature dedicated I2C SDA and SCL pins, analog pins A5 and A4 were used instead. Using I2C is a powerful way to interface with peripheral accessories while using only a minimum number of pins. For comparison, the same display could have been purchased to be used with SPI communication protocol, but this switch would have taken four dedicated pins rather than two. Though pin usage was not a huge concern on this project, there are many projects in which it is, and I2C greatly helps to decrease pin usage.

