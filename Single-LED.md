A very simple implementation of a LED on a breadboard
# Components
* Breadboard
* LED (yellow) see Special Details
* 330/390 ohm resistor for Arduino, 680 ohm resistor for Raspberry Pi
* [jumper wires](https://www.adafruit.com/product/1956) for Arduino - for Raspberry Pi add a [Cobbler](https://www.adafruit.com/product/2029)
# Installation
1. Install components as shown in the diagram below (Arduino).
![Single LED](https://github.com/areedee/electronic-hobby/blob/master/hardware/single_led_bb.png?raw=true)
1. Install components as shown in the diagram below (Raspberry Pi).
![Single LED](https://github.com/areedee/electronic-hobby/blob/master/hardware/single_led_pi_bb.png?raw=true)
> Note that the LED is a diode, and is intended to work in one direction with the anode at a higher voltage and the cathode at a lower voltage. Typically, [the anode has a longer leg](https://learn.sparkfun.com/tutorials/polarity/diode-and-led-polarity). If the LED doesn't work later, turning it around may fix the problem.
# Special Details
## Choosing Resistor Size
To understand which resistor to use, it is necessary to understand some basic details of LEDs and use Ohm's Law:
> V = I x R 

![Single LED schematic](https://github.com/areedee/electronic-hobby/blob/master/hardware/single_led_schem.png?raw=true)

The circuit for the LED includes both a LED and a resistor. Both components have a voltage drop, but in calculations the LED is assumed to have no resistance. The LED (V(led)) is designed to have a voltage drop called a forward voltage typically between 1.8 and 3.3 V with a forward current typically around 20 mA. Without the resistor, the current in the circuit could increase until the LED is damaged. The resistor is sized to get the circuit to have the current that the LED is designed for (or less if you want the LED to be less bright).
> V(total) = V(led) + V(res)

> V(total) will be 5V for Arduinos (used in this example) and 3.3V for Raspberry Pi

> V(led) will be assumed to be 2V for this example, and we will assume a desired 10mA current (I(res)) for a dim light

> R(res) = ((V(total) - V(led)) / I(res) = ( 5 - 2 ) / 0.010 = 300 Ohm

Note that there are benefits to a circuit with lower current. A bright LED may not normally be needed. 

## Raspberry Pi Issues
The Raspberry Pi GPIO (general purpose input/output) pins operate at 3.3 V, which can be closer to the forward voltage of the LEDs. In the example above, a 680 Ohm resistor will provide a 2 mA current.
> R(res) = ((V(total) - V(led)) / I(res) = ( 3.3 - 2 ) / 0.002 = 650 Ohm

The lower current is a good thing on the Raspberry Pi, as the GPIO driver for the Raspberry Pi has limited power capacity, and has an upper limit of total current on the pins of 50 mA, with a per pin maximum of 2 to 16 mA. If you have too many high current outputs, it may damage the driver. The 3 mA current in my test with a 390 ohm resistor was pulling the output pin down to 3.1 V.
# References
* [https://learn.adafruit.com/lets-put-leds-in-things/from-scratch](https://learn.adafruit.com/lets-put-leds-in-things/from-scratch)
* [https://learn.sparkfun.com/tutorials/polarity/diode-and-led-polarity](https://learn.sparkfun.com/tutorials/polarity/diode-and-led-polarity)
* [https://en.wikipedia.org/wiki/LED_circuit](https://en.wikipedia.org/wiki/LED_circuit)
* [http://www.electronicshub.org/light-emitting-diode-basics/](http://www.electronicshub.org/light-emitting-diode-basics/)
* [https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=12498](https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=12498)