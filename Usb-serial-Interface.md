this page describes how to controlle the pbp via the usb connector and a serial terminal. 

# how to connect to the serial port
## connection settings
* Baud rate: 9600 
* data bits: 8
* stop bits: 1
* parity: None
* Flow control: XON/XOFF

# comands
add a table off all comands and description 
## VSET
VSET {value}
setting the vset to value 

example: 
VSET 3.3 -> setting vset to 3.3 Volt

## ISET
ISET {value}
setting the iset to value 

example: 
ISET 100 -> setting vset to 100 mA

## ON
turning powersupply output on

## OFF
turning powersupply output off