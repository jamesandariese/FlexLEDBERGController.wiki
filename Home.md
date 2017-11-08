### A SmartThings and WiFi controller for the LEDBERG flexible light strip from Ikea.

## This project requires some hardware!

Here's a picture.  I'll add a schematic some time.  It's a *really* basic MOSFET switch connected to PWM outputs on the ESP32 though.  If you're up to build this project, you probably can just guess how it works :D

Here's a hint at a single channel.  Remember that LED strips typically give +V and a bunch of grounds.  This circuit switches the ground's availability via a MOSFET.

[Circuit Simulation](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+10.20027730826997+50+5+43%0Av+160+288+160+80+0+0+40+5+0+0+0.5%0Aw+160+288+288+288+0%0Ar+288+80+288+192+0+1000%0Av+512+288+512+80+0+0+40+24+0+0+0.5%0Aw+512+288+432+288+0%0Ar+432+80+432+192+0+1000%0Aw+432+288+288+288+0%0Aw+432+192+432+208+0%0Aw+432+240+432+288+0%0Ar+288+192+352+192+0+1000%0Aw+352+192+352+224+0%0Aw+352+224+384+224+0%0Af+384+224+432+224+0+1.5+0.02%0Ar+352+224+352+288+0+1000000%0As+160+80+288+80+0+1+false%0A162+512+80+432+80+1+2.1024259+1+0+0+0.01%0A)


![My first version](https://raw.githubusercontent.com/jamesandariese/FlexLEDBERGController/master/IMG_20171105_185238.jpg)

[![IKEA LEDBERG Flexible Light Strip](http://www.ikea.com/us/en/images/products/ledberg-led-light-strip-flexible-assorted-colors__0405251_PE566662_S4.JPG)](http://www.ikea.com/us/en/catalog/products/30359714/)

[IKEA LEDBERG Flexible Light Strip](http://www.ikea.com/us/en/catalog/products/30359714/)