This page describes how to control Ember via the usb connector and a serial terminal. 

# How to connect to the serial port
## Connection settings
* Baud rate: 115200
* data bits: 8
* stop bits: 1
* parity: None
* Flow control: XON/XOFF

## Terminal software
I am using [putty](https://www.putty.org/) and here is a [guide](https://www.youtube.com/watch?v=-BzbcDQ0FBI) on how to use it.

# Commands
Commands are activated with a new line "/n"
if a invalid command is detected an error message is reported back: "invalid command: [command]". Symbols after a valid command is ignored.

## HELP 
Returns a list of all commands. 

## VSET
VSET {value}
Setting target voltage to value. 

returning: "Setting max voltage"

example: 
VSET 3.3 -> Setting target voltage to to 3.3 Volt

## ISET
ISET {value}
Setting the target current to value 

returning: "Setting max Current"

example: 
ISET 100 -> Setting target current to 100 mA

## ON
turning power supply output on

returning: "Turning on Power supply"

## OFF
Turning power supply output off

returning: "Turning off Power supply"

## VGET
Reading voltage messurment 

returning: "[value]" unit is volt

example: 
VGET -> "3.3"

## IGET
reading Current measurement

returning: "[value]" unit is mA 

example: 
IGET  -> "100" 

## VGET
Reading voltage measurement 

returning: "[value]" unit is volt

example: 
VGET -> "3.3"

## BATGETP
Reading battery level, output on percentage

returning: "[value]" unit is % 

example: 
BATGETP -> "75.217657"

## BATGETV
Reading battery level, output in voltage

returning: "[value]" unit is volt

example: 
BATGETV -> "4.028320"

## TEMPGET
Reading temperature. The temperature is measured inside the RP2040 MCU. 

returning: "[value]" unit is Celsius

example: 
BATGETV -> "43.055138"

# Tips
* When using lots of iset and vset from a script, remember to read reply or your computers inputbuffer will fill up and communication will fail. 
* If connecting via C# add port.RtsEnable = true; port.DtrEnable = true; 