In this manual, how to use the blue smoke portable benctop powersupply (pbp) will be described. 

***

# Terminals: 
### Power terminals:
There is two power terminals, one for the negative(black) supply and one for the positive(red). 
Using 4mm banana plugs is the easiest way to connect to this terminals, but you can also screw down stripped wiers. 

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/banana_connected.jpg" width="200">
![banana_connected](https://user-images.githubusercontent.com/16391237/198215184-bc66f2f2-835d-4280-a1d4-25e9de8de068.jpg | width="200")

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/wires_connected.jpg" width="200">
![wires_connected](src="https://user-images.githubusercontent.com/16391237/198215225-efec2eac-a4c0-40d1-a701-546bb295bda7.jpg" width="200")

### Usb-c connector:
With this connector you can charge your pbp. Connect with a usb cable to a charger or to your computer. The usb source need to be able to deliver 500mA witch should be almoust every usb powersource. The pbp can be used while chargning, and having it pluged in will increase battery life when the powerdraw it high. Se chargning symbol for more about charging. For andvanced programming se [usb-uart interface page](/usbusb-uart_interface)

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/usbc_connection.jpg" width="200">

If you for do want to have the device isolated from usb you can use a usb isolator device. This is nessesary if you connect multiple powersupplies in series, or for any other reason want the 0V level of the powersupply to be diffrent form the usb charger's 0V. It may also be a good idea if you are powering a device that you do not trust to not send out dagnures voltage spikes that may pass trough the powersuppyl and into your expensive computer.
I can recommend this usb-isolator: https://www.seeedstudio.com/USB-Isolator-p-4098.html
 

***
# Buttons
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/front_knobs.jpg" width="500">

### Power button:
Press this button to turn on or off the pbp 

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/on_off_button.jpg" width="200">

### Set current(Iset) button: 
Press this button ones to go into current sett mode. In this mode the encoder can be used to ajust Iset value. Press again or wait to exit current sett mode. 

### Set voltage(Vset) button:
Press this button ones to go into voltage sett mode. In this mode the encoder can be used to ajust Vset value. Press again or wait to exit voltage sett mode.

### Encoder ratation:  
When in current or volttage set mode, rotate left or right to adjust the value.

### Encoder pushbutton:
when in current or volttage set mode, press the encoder to adjust the resolution for the encoder rotation. 

### Output enable button:
This button enables/disables the output terminals. When the output is disabled, 0V will apllay on the output terminal. When enabled, ouput voltage/current will be applyed acording to iset and vset. 


# Display elements
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/front_display.jpg" width="500">
### Battery power: 
This show the current charge of the battery. The time value indicates estimated battery life left with current power draw. 
A chrging symbol indicates that the power draw is less than the charging current, and when dis shows the time value indicates time to fully carged


### Vset:
This value is the dessiered ouput voltage. If not the current draw is higher than the current limit, the ouput voltage will be this value. 

### Voltmeter: 
This is the acutal messured voltage accross the output port. 

### Iset: 
Setting the current limit. If the current output is higher than this value the voltage will drop until the current is equal to this value. 

### Ampermeter
This shows the actual messured current at the output 

### Watmeter:
P=U*I This is just the current and voltage multiplyed to gether so that you don't have to. 

### Outputstate:
Indicates if the output is turned on or off. Press the output button to change this state. 


### Eksamples 
## Turning on a led:   
You will need: 
* 1x [Light emmitting diode](https://www.digikey.no/no/products/detail/everlight-electronics-co-ltd/MV5064MP4B/2691249) 

1. Us the on/off switch to turn on the device.
a logo vil appear on the screen, and after a few secound the device will be ready.
 
2. Make sure the output is turned off, if not press the output switch so that it turns off. 

3. Use the screw therminals to fasthen the led to the output port. make sure the cathode(short legg) is connected to the negativ/black termanal and the anode(long leg) is connected to the positiv/red terminal. 
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/connecting_led.jpg" width="200">

4. Before we turning the output on we need to make shoure the voltage and current is set correctly. 
the most importen setting for a LED is the current. 10 mA will make the led light up, and over 20 mA is to mutch and will damage the led.
press the sett current button, and then use the encoder to adjust the iset value. Press the button to change witch digget you are adjusting. 

Set Iset to 10mA. 

Press the iset button again to stop adjusting iset, or just wait. 

5. For the voltage will in this application be limited when the current of reaches its limit, it only need to be large enoght that the diode starts conducting current. This will happen around 1.7V (for red leds), so the voltage can be set anyware above that. 
press the voltage sett button and use the encoder to ajust Vset. 

Set Vset to 5V   

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/led_connected.jpg" width="200">

Now everything is ready to tray turning on the led.

6. 
Press the output on/off button to enable the output with the settings we just set. 

The led should turn on. 

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/led%20on.jpg" width = "200">

You should also se that the measured current is 10mA and the measured voltage is some where around 1.7V. 

Also notice that the expected battery life is reduced when power is used by the led.

7. Try to reduce the current troght the led down to 5mA, you should se that the led is dimmed 
 
 