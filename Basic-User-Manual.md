In this manual, how to use the blue smoke portable benctop powersupply (pbp) will be described. 

***

# terminals: 
* power terminals
There is two power terminals, one for the negative(black) supply and one for the positive(red). 
Using 4mm banana plugs is the easiest way to connect to this terminals, but you can also screw down stripped wiers. 


* usb-c connector
With this connector you can charge your pbp. Connect with a usb cable to a charger or to your computer. The usb source need to be able to deliver 500mA witch should be almoust every usb powersource. The pbp can be used while chargning, and having it pluged in will increase battery life when the powerdraw it high. Se chargning symbol for more about charging.
   > for andvanced programming se [usb-uart interface page](/usbusb-uart_interface)

***

# buttons
* power button
press this button to turn on or off the pbp 
* set current button 
press this button ones to go into current sett mode. In this mode the encoder can be used to ajust Iset value. press again or wait to exit current sett mode. 
* set voltage button 
press this button ones to go into voltage sett mode. In this mode the encoder can be used to ajust Vset value. press again or wait to exit voltage sett mode.
* encoder ratation 
when in current or volttage set mode, rotate left or right to adjust the value.
* encoder pushbutton
when in current or volttage set mode, press the encoder to adjust the resolution for the encoder rotation. 
* output enable button
This button enables/disables the output terminals. when the output is disabled, 0V will apllay on the output terminal. When enabled, ouput voltage/current will be applyed acording to iset and vset. 
***

# display elements
* battery power 
This show the current charge of the battery. The time value indicates estimated battery life left with current power draw. 
A chrging symbol indicates that the power draw is less than the charging current, and when dis shows the time value indicates time to fully carged


* vset
This value is the dessiered ouput voltage. If not the current draw is higher than the current limit, the ouput voltage will be this value. 
* voltmeter 
This is the acutal messured voltage accross the output port. 
* iset 
setting the current limit. if the current output is higher than this value the voltage will drop until the current is equal to this value. 
* ampermeter
this shows the actual messured current at the output 
* watmeter
P=U*I this is just the current and voltage multiplyed to gether so that you don't have to. 
* outputstate
indicates if the output is turned on or off. Press the output button to change this state. 

 

