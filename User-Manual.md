# Terminals: 
## Power binding posts:
There is two power terminals, one for the negative(black) supply and one for the positive(red). 
Using 4mm banana plugs is the easiest way to connect to this terminals, but you can also screw down stripped wires. 

<img src="https://user-images.githubusercontent.com/16391237/198215184-bc66f2f2-835d-4280-a1d4-25e9de8de068.jpg" width="200"/>
<img src="https://user-images.githubusercontent.com/16391237/198215225-efec2eac-a4c0-40d1-a701-546bb295bda7.jpg" width="200"/>

## USB-C connector:
With this connector you can charge the device. Connect to an USB port on a charger unit or on your computer. The USB charger need to be able to deliver 500mA, which should be almost every usb powersource out there. The Ember can be used while charging. The power draw from the supply can be higher than the charging current, and in that case, the battery life will be extended by having the charger connected. See section about "Chargning symbol" for more about charging. The usb port can also be used to control the unit via a USB-serial interface. For more about that see [usb-uart interface page](/usbusb-uart_interface). In addition the usb port can be used to upload firmware to internal microcontroller, more about that in [Programming Toolchain setup](/Programming-toolchain-setup). 

<img src="https://user-images.githubusercontent.com/16391237/198218258-df14e488-d397-4ad7-8379-cf371fb40830.jpg" width="200">

### Isolation
The negative terminal and GND in the USB connector is connected together. Usually, this is not a problem, but if you connect multiple power supplies in series, or for any other reason want the 0V level of the power supply to be different from the usb chargers 0V, it can be. The easiest solution is to disconnect the USB cable when you have problems with multiple ground voltage levels. Another solution is to use a usb isolator device. I use [this one](https://www.seeedstudio.com/USB-Isolator-p-4098.html). Also, it you have the power supply plugged in to a expensive computer and are using the power supply to power a project that may create voltage spikes I would recommend using a usb isolator to protect your pc.  

***
## Buttons
<img src="https://user-images.githubusercontent.com/16391237/198218402-f8bfec00-39e8-47fc-a03e-890600238203.jpg" width="500">

### Power button:
Press this button to turn on or off the pbp 

<img src="https://user-images.githubusercontent.com/16391237/198218442-eb489b28-8a65-4114-a6bf-ad8a74c763c9.jpg" width="200">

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


## Display elements
<img src="https://user-images.githubusercontent.com/16391237/198218827-271fa827-7142-4154-bc1d-f082f5475c3a.jpg" width="500">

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
<img src="https://user-images.githubusercontent.com/16391237/198219029-9db7d605-9c65-4f10-b122-b317b608121a.jpg" width="200">

4. Before we turning the output on we need to make shoure the voltage and current is set correctly. 
the most importen setting for a LED is the current. 10 mA will make the led light up, and over 20 mA is to mutch and will damage the led.
press the sett current button, and then use the encoder to adjust the iset value. Press the button to change witch digget you are adjusting. 

Set Iset to 10mA. 

Press the iset button again to stop adjusting iset, or just wait. 

5. For the voltage will in this application be limited when the current of reaches its limit, it only need to be large enoght that the diode starts conducting current. This will happen around 1.7V (for red leds), so the voltage can be set anyware above that. 
press the voltage sett button and use the encoder to ajust Vset. 

Set Vset to 5V   

<img src="https://user-images.githubusercontent.com/16391237/198219029-9db7d605-9c65-4f10-b122-b317b608121a.jpg" width="200">

Now everything is ready to tray turning on the led.

6. 
Press the output on/off button to enable the output with the settings we just set. 

The led should turn on. 

<img src="https://user-images.githubusercontent.com/16391237/198219282-354c7ea3-f28b-4012-b84e-94e37356c8f0.jpg" width = "200">

You should also se that the measured current is 10mA and the measured voltage is some where around 1.7V. 

Also notice that the expected battery life is reduced when power is used by the led.

7. Try to reduce the current troght the led down to 5mA, you should se that the led is dimmed 
 
 