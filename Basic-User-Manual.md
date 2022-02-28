In this manual, how to use the blue smoke portable benctop powersupply (pbp) will be described. 

***

# terminals: 
### power terminals:
There is two power terminals, one for the negative(black) supply and one for the positive(red). 
Using 4mm banana plugs is the easiest way to connect to this terminals, but you can also screw down stripped wiers. 

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/banana_connected.jpg" width="200">
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/wires_connected.jpg" width="200">

### usb-c connector:
With this connector you can charge your pbp. Connect with a usb cable to a charger or to your computer. The usb source need to be able to deliver 500mA witch should be almoust every usb powersource. The pbp can be used while chargning, and having it pluged in will increase battery life when the powerdraw it high. Se chargning symbol for more about charging. For andvanced programming se [usb-uart interface page](/usbusb-uart_interface)

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/usbc_connection.jpg" width="200">


***
# buttons
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/front_knobs.jpg" width="500">

### Power button:
press this button to turn on or off the pbp 

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/on_off_button.jpg" width="200">

### set current button: 
press this button ones to go into current sett mode. In this mode the encoder can be used to ajust Iset value. press again or wait to exit current sett mode. 

### set voltage button:
press this button ones to go into voltage sett mode. In this mode the encoder can be used to ajust Vset value. press again or wait to exit voltage sett mode.

### encoder ratation:  
when in current or volttage set mode, rotate left or right to adjust the value.

### encoder pushbutton:
when in current or volttage set mode, press the encoder to adjust the resolution for the encoder rotation. 

### output enable button:
This button enables/disables the output terminals. when the output is disabled, 0V will apllay on the output terminal. When enabled, ouput voltage/current will be applyed acording to iset and vset. 


# display elements
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/front_display.jpg" width="500">
### battery power: 
This show the current charge of the battery. The time value indicates estimated battery life left with current power draw. 
A chrging symbol indicates that the power draw is less than the charging current, and when dis shows the time value indicates time to fully carged


### vset:
This value is the dessiered ouput voltage. If not the current draw is higher than the current limit, the ouput voltage will be this value. 

### voltmeter: 
This is the acutal messured voltage accross the output port. 

### iset: 
setting the current limit. if the current output is higher than this value the voltage will drop until the current is equal to this value. 

### ampermeter
this shows the actual messured current at the output 

### watmeter:
P=U*I this is just the current and voltage multiplyed to gether so that you don't have to. 

### outputstate:
indicates if the output is turned on or off. Press the output button to change this state. 


### Eksamples 
## Turning on a led:   
you will need: 
* 1x [Light emmitting diode](https://www.digikey.no/no/products/detail/everlight-electronics-co-ltd/MV5064MP4B/2691249) 

1. us the on/off switch to turn on the device.
a logo vil appear on the screen, and after a few secound the device will be ready.
 
2. make sure the output is turned off, if not press the output switch so that it turns off. 

3. use the screw therminals to fasthen the led to the output port. make sure the cathode(short legg) is connected to the negativ/black termanal and the anode(long leg) is connected to the positiv/red terminal. 
<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/connecting_led.jpg" width="200">

4. Before we turning the output on we need to make shoure the voltage and current is set correctly. 
the most importen setting for a LED is the current. 10 mA will make the led light up, and over 20 mA is to mutch and will damage the led.
press the sett current button, and then use the encoder to adjust the iset value. Press the button to change witch digget you are adjusting. 

set Iset to 10mA. 

press the iset button again to stop adjusting iset, or just wait. 

5. for the voltage will in this application be limited when the current of reaches its limit, it only need to be large enoght that the diode starts conducting current. This will happen around 1.7V (for red leds), so the voltage can be set anyware above that. 
press the voltage sett button and use the encoder to ajust Vset. 

set Vset to 5V   

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/led_connected.jpg" width="200">

Now everything is ready to tray turning on the led.

6. 
Press the output on/off button to enable the output with the settings we just set. 

the led should turn on. 

<img src="https://github.com/Blue-Smoke-Electronics/PBP/blob/main/wiki/images/led%20on.jpg" width = "200">

You should also se that the measured current is 10mA and the measured voltage is some where around 1.7V. 

Also notice that the expected battery life is reduced when power is used by the led.

7. try to reduce the current troght the led down to 5mA, you should se that the led is dimmed 
 
 