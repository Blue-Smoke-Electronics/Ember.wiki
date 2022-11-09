this page describes how to controlle the pbp via the usb connector and a serial terminal. 

# how to connect to the serial port
## connection settings
The serial connection is emulated over usb, so this setting should not matter, but you could setup your serial terminal like this. 
* Baud rate: 115200
* data bits: 8
* stop bits: 1
* parity: None
* Flow control: XON/XOFF

# comands
Comands are activated with a new line "/n"
if a invalid comand is detected a error message is reported back. "invalid comand: [comand]" 
if invalid data is entered, send a new line to clear comand. symbols after a valid command is ignored.


## VSET
VSET {value}
setting the vset to value 

returning: "seting max Voltage"

example: 
VSET 3.3 -> setting vset to 3.3 Volt

## ISET
ISET {value}
setting the iset to value 

returning: "seting max Current"

example: 
ISET 100 -> setting vset to 100 mA

## ON
turning powersupply output on

returning: "Turning on Powersupply"

## OFF
turning powersupply output off

returning: "Turning off Powersupply"

## IGET
IGET
reading Current messurment

returning: "[value]" unit is mA 

example: 
IGET  -> "100" 

## VGET
VGET
Reading voltage messurment 

returning: "[value]" unit is volt

example: 
VGET -> "3.3"

## BATGET
BATGET
Reading battery level

returning: "[value]" unit is % 

example: 
BATGET -> "75"

# Tips
* when using lots of iset and vset from a script, remember to read reply or your computers inputbuffer will fill up and comunication will fail 
* if connecting via C# add port.RtsEnable = true; port.DtrEnable = true; 