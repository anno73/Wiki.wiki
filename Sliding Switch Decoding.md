# Sliding Switch Decoding

Sometimes you want to select a specific setting on your microcontroller. 
The simplest way would be to bind each setting to a dedicated input pin.

A mechanical switch to make the settings would be a rotary switch with 1 common pin and multiple pins connected each in turn depending on the setting of the switch. Tie the common pin to ground and configure each input pin on your microcontroller is input-pullup. An extreme example would be a 1P12T (1 pole 12 throw) version which would need 12 IO pins - which is a lot.

You can also use a sliding switch like an [SS24E01-G5](https://www.aliexpress.com/wholesale?SearchText=ss24e01-g5&SortType=total_tranpro_desc) with the restriction that these do not exist for e.g. 12 positions.

These are fine unless you have the need for not too many states, because you might run out of pins fast.

## Bus integration

A possible solution to save pins would be to use an additional IC and connect to the pins there. This external IC then can be attached via I2C or SPI to your controller, reducing the pin cost a lot. 
An I2C version would be a PCF8574 or a MCP23008/MCP23017. SPI is provided by MCP23S0/S17.
These cips reduce the IO pins needed to two for I2C and 3 for SPI.

## Analog Pin integration

An alternative solution would be to use the A/D converter on your uC. Depending on the switch setting a different voltage is then measured and interpreted.
This can easily be achieved by adding a "resistor ladder". Connect first switch pin to Vcc, then a resistor to the next switch pin and so on. The last pin connect to GND. The common pin then is attached to the ADC pin of your uC. Set the DAC to continuous conversion and e.g. have it generate an interrupt on conversion end. Interpret the voltage then as the switch setting.

This works fine with all rotary switches and most sliding switches.

But some sliding switches are different in that they do not connect to a common pin! At least not at first sight...

## Special sliding switches

The possibility is high to have one of those switches, when all pins are present at the bottom (unlike the SS24E1-G5 from above).

### 1 Row, 3 Position, 5 Pin

Chances are good that these switches bridge e.g. 1-3, 2-4, 3-5.
So here you connect 2 & 3 and treat them as the common pole.

### 1 Row, 4 position, 6 Pin

Here I also would expect to get bridges on 1-3, 2-4, 3-5, 4-6.
Connect 3 & 4 and treat them as common pole.

### Nasty sliding switches

But there are also even nastier switches. These bridge depending on the slider setting 1-2, 2-3, 3-4, ...

#### 2 Row, 4 Position, 2x5 Pin

There are two rows of 5 pins each, row a and row b.
Assuming your uC can cope with analog signals between 0V and Vcc (ESP8266 can not!):
Connect pins 2a, 2b and 3a to the A/D converter on your uC. Add a pull-up resistor R1 to Vcc aswell.
Add a resistor R2 from 3b to ground.
Add a resistor R3 from 4a to ground.

Suitable values are
R1 = 10k
R2 = 20k
R3 = 6k8
for somwwhat evenly distributed voltage values.
