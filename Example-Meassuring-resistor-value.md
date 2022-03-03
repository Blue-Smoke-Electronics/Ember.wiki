The pbp can not dirrectly be used to messure the resistance of a resistor, but wiht help of ohms law it can easely be calculated. 

# You will need
* a resistor of unknown value

# How to


Ohms law states U(voltage) = R(resistence)*I(current). This Can be rewriten as R=U/I. This means that if we can messure the current and voltage across a resistor we can use ther resoults to calculate the resistance value. 

The first step then is to use the to apply voltage and current to the resistor, so start with connecting the pbp to the resistor. 
A good way to connect resistors and other components togheter is with a bredboard. Use solid core wires to connect the bredboard to the pbp. 
you can alsa use the screw terminals to connect the resistor directly. 

1. connect the resistor

Before you apply power to the resistor we have to talk about the power through the resisotr, bacause to mutch power can resoult in the resistor being damaged by heat or even catching fire. Power is given by the formula P(power)=U(Voltage)*I(current) so when we can controll the voltage an current, we also controll the power. A typical resistor can handel 0.25W of power. If we chouse(a gues) to set the Voltage limit to 5V, a current limit of 0.25W/5V = 50mA garante that the power newer exceeds 0.25W. 

2. set Vset to 5V and Iset to 50mA and turn on the output 

Now if we are lucky and 5V was a good gues and we have a voltage and a current that we can plug in to the formula R = U*I. If we are unlucky and the resistor is very large the current will be messured as somthing close to 0mA and if the resistor is very smal the voltage will be close to 0V. If the voltage is close to 0V try dobeling Iset and halfing the Vset until the powerloss in the resistor is U*I > 0.1W. Higher power leeds to a more accurate reading of the resistance. if current is close to 0 dobbel the voltage and half the curret until some power is goint trogut the resistor. 

3. Calculate resistance R = U(voltage)/I(current) 

Congratulations, you now know the value of the resistor. If you want to check youre answer, try to decode the coler cods makings if the resistor have some.    