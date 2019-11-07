<img src="https://raw.githubusercontent.com/jgillick/ThunderPack/master/images/pinout.svg" alt="Pinout diagram" />

_([png version](./images/pinout.png))_

A more complete list of the functions the pins can do can be found in table 17 (page 51) of the [datasheet](https://www.st.com/resource/en/datasheet/stm32l072kz.pdf).

## Power

* `Ground`
* `USBv+` - Direct line to USB power.
* `Batt+` - Direct line to the battery.
* `3.3v` - The regulated 3.3v output. (300mA max)
* `Vin` - Provided after the on/off switch and to the 3.3v regulator. Either `Batt+` or `USBv+`.


## High-power outputs
There are 4 high-power outputs, which are each powered by a MOSFET to ground and can drive up to 2.3A, each. The usual circuit is to connect the anode (+) of an LED to `Batt+` and the cathode (-) side to one of these outputs. Then simply drive the pin with the microcontroller.

* `PA0` - LED1
* `PA1` - LED2
* `PA2` - LED3
* `PA3` - LED4

## Special dedicated pins

* `PB4` - Tactile button
* `PA11` - USB D-
* `PA12` - USB D+

## GPIO
Other general-purpose IO pins:

* `PA4`
* `PA5`
* `PA6`
* `PA7`
* `PA8`
* `PA9`
* `PA10`
* `PA13`
* `PA14`
* `PB5`
* `PB6`
* `PB7`
