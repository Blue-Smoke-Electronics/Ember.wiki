[![Watch the video](https://i3.ytimg.com/vi/u6bkM1FQHos/maxresdefault.jpg)](https://www.youtube.com/watch?v=u6bkM1FQHos)
Take a look at this [video](https://www.youtube.com/watch?v=u6bkM1FQHos)

<iframe
    width="640"
    height="480"
    src="https://www.youtube.com/embed/UmX4kyB2wfg"
    frameborder="0"
    allow="autoplay; encrypted-media"
    allowfullscreen
>
</iframe>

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
# Buttons
<img src="https://user-images.githubusercontent.com/16391237/201093352-43b41300-e393-4845-bb46-7e657b38047c.JPG" width="500">

## Power button:
Press this button to turn on or off the device.

If the device freezes you can hold this down 10 seconds for a hardware reset (same as screwing it open and plugging the battery in and out).
Battery charging state estimation will not be accurate before the device is fully charged after a hardware reset.   

## Set Voltage encoder: 
Turn to increase or decrease target voltage. Press it to change which digit to adjust.   

## Set Current encoder: 
Turn to increase or decrease target Current limit. Press it to change which digit to adjust.   

## Output on/off button:
This button enables/disables the output terminals. When the output is disabled, 0V will be applied on the output terminal. When enabled, output voltage/current will be applied according to target voltage and current limits. 


# Display elements
<img src="https://user-images.githubusercontent.com/16391237/201108279-77c56a13-48aa-4770-96f8-4fa3c6ee23a8.jpg" width="500">

## Battery power: 
This show the current charge of the battery. The time value indicates estimated battery life left with current power draw. 
When a charger is connected a lightning bolt appears. If a green arrow shows, the charging value is greater than power draw and the pattery is being charged. The time now indicates time until battery is fully charged. If a red arrow shows, the power draw is greater than the charging and battery is being depleted. The timer shows the time until battery is empty. 

Charger not connected, 12 hours of battery life left.  

<img src="https://user-images.githubusercontent.com/16391237/201110440-8481be86-0f2b-4bb6-8bab-67d80a81822f.png" width="100"/>

Charger connected, 1 hour until battery is fully charged. 

<img src="https://user-images.githubusercontent.com/16391237/201110455-f095e6df-c098-4248-bc10-3fb2939728cf.jpg" width="100"/>

Charger connected, 32 min until battery is empty. 

<img src="https://user-images.githubusercontent.com/16391237/201110472-492847b7-cdda-4fde-807c-8852c520ef72.jpg" width="100"/>

## voltage target
This value is the desired output voltage. If the current draw is lower than the current limit, the output voltage will be this value. 

## Measured voltage: 
This is the actual measured voltage across the output port. 

## Target current: 
Setting the current limit. If the current output is higher than this value the voltage will drop until the current is equal to this value. 

## Measured Current
This is the actual measured current across the output port. 



## Output on/off:
Indicates if the output is turned on or off. Press the output button to change this state. 

output is no:

<img src="https://user-images.githubusercontent.com/16391237/201112939-44fcb580-3ee1-45af-b00e-ae1abe6c4ef5.png" width="100"/>

output is off:

<img src="https://user-images.githubusercontent.com/16391237/201112955-ea2153d1-c6c5-4e5b-97dc-943e5a0e48bf.jpg" width="100"/>

## Warning symbols
<img src="https://user-images.githubusercontent.com/16391237/201115882-28e643b6-252f-4fdf-b82b-e7abd4719c17.png" width="100"/>

The device is to hot. The output is automatically disabled. 

<img src="https://user-images.githubusercontent.com/16391237/201116277-acc865e5-4536-41d1-b500-9d91ddf4bda5.png" width="100"/>

The battery is empty, please charge. If the device is left on is this mode for to long, the device will not power on until charged. Leaving the device uncharged for to long my damage the battery. 


# Road ahead
If you want to test out the power supply to get use to it, try following some of the example projects on this wiki. for example, try [Lighting up a LED](Example-Lighting-up-a-LED).  





 