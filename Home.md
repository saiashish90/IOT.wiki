**Welcome to the IOT wiki!**
This project lets you to build a set of home made IOT conected smart lights that can be connected to via the BLYNK IOT application and/or be voice controlled using the Google assistant.

**Things that we will need for this project:**
1)Some form of LED light strip that can be controlled with a microcontroller. I have used a Neopixel strip.
2)ESP8266 WIFI Board
3)A suitable power supply for the led strip and microcontroller.

**Hardware**
First we will look at the hardware aspect of the light.
If you are using a neopixel then you can use a single 5v power supply as both of them run on the same voltage level.
As for the amperage, you will need a power supply capable of pushing out (number of led on the strip)*0.6 amps.
Wire the circuit as shown in the diagram.

**Software**

[BLYNK SETUP](https://github.com/saiashish90/IOT/wiki/BLYNK-Setup)

[Google Assistant Setup](https://github.com/saiashish90/IOT/wiki/Google-Assistant-Setup)

Depending on if you want to use only BYLNK or both BLynk and google home flash the respective code onto the esp board after entering your wifi credentials and the BLYNK AUTH token.

(Sinric server and related software is run by githud user kakopappa. Here is a link to his (profile.https://github.com/kakopappa))
