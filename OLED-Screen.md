# The Display
![OLED Screen](https://github.com/zaneshreve/ECE387Final/blob/master/Pics/oled.jpg)

For the face of the watch, a 0.96" OLED screen was chosen, as the size was appropriate for the scope of this project and the nature of OLED allows for a more versatile visual display than an LCD screen would have provided. The screen communicates with the Arduino Nano via I2C communication. 

The screen I purchased is a one-off based on Adafruit's I2C 0.96" OLED screen. Because of this, I was able to take advantage of Adafruit's library created for this particular screen. This allowed the OLED to act just as simply as if I were writing to an LCD screen, but in a much cleaner form factor. In the interest of simplicity, graphics such as images were not written to the screen, though there is support (in other, more diverse libraries) on such a device. 