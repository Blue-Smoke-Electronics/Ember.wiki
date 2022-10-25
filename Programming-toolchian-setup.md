This guide will discribe how to setup the toolchain for programming the pbp with your own firmware. **BE AWARE, THIS MAY DAMAGE YOUR DEVICE!!!**

Do this first: 
https://shawnhymel.com/2096/how-to-set-up-raspberry-pi-pico-c-c-toolchain-on-windows-with-vs-code/
    problems with installing mingw: https://stackoverflow.com/questions/46455927/mingw-w64-installer-the-file-has-been-downloaded-incorrectly

Then do this: 
https://www.digikey.no/en/maker/projects/raspberry-pi-pico-and-rp2040-cc-part-1-blink-and-vs-code/7102fb8bca95452e9df6150f39ae8422

Settup debuger:
https://www.digikey.no/en/maker/projects/raspberry-pi-pico-and-rp2040-cc-part-2-debugging-with-vs-code/470abc7efb07432b82c95f6f67f184c0



# Build a picoprobe programmer 
To connect your pc to the power supply I use a raspberry pi pico with the picoprobe firmware. 
This is what you will need to do to turn a Pico into a programmer for the pbp.

You will need:
- 1 [raspberry pi pico](https://www.digikey.no/en/products/detail/raspberry-pi/SC0915/13624793)
- 1/2 [Cable 10-PIN 2X5 SOCKET-SOCKET 1.27MM](https://www.digikey.no/en/products/detail/adafruit-industries-llc/1675/6827142)
- 1 small cable tie
- 30 cm electricians tape 
- soldering iron 
- wire cutters
 
## Connect cables 
Use the wire cutter to cut free the ends of the wire, and strip the ends.
connect the first wire, the red one to gnd.
skip the second.
The third to gp5.
The forth to gp4.
The fifth to gp2.
The sixth to gp3.
skip the last four.

![picoprobe_wireing](https://user-images.githubusercontent.com/16391237/197782928-ffec2244-9ce1-44b3-8be5-e308e017dc8c.jpg)

Use a soldering iron to fasten the wires.
then, use a cable tie to fasten the hole wire to the Pico pcb so that it can't be pulled lose. 
last tape over the wires to give them some protection.

## Upload software
We then need the Picoprobe software on the Pico bord. 
Download the firmware from [here](https://datasheets.raspberrypi.com/soft/picoprobe.uf2)
Next press and hold the bootsel button on the Pico while connecting it with a usb cable to your computer.
Is should then show up as a usb memory stick on your computer. 
copy the downloaded picoprobe.uf2 file into this new location. 
The memory stick should disconnect and the new software should be on the Pico bord.


