The first place to start is to get one of the [examples](/jgillick/ThunderPack/tree/master/examples) running (Blink is a good first one). 

There are examples written in a variety of libraries/environments, so what's the difference?

* [Arduino](./Arduino) - A common starting place for hobbyists, artists and those new to programming hardware.
* [ChibiOS](./ChibiOS) - A compact [real-time operating system](https://en.wikipedia.org/wiki/Real-time_operating_system) which includes threads & it's own hardware abstraction layer.
* [LibOpenCM3](./libopencm3) - An open source and comprehensive hardware abstraction layer.
* [STM32Cube](./STM32Cube) - The default hardware abstraction layer provided by STMicroelectronics, with quite a few lower level APIs.

# Arduino

Arduino is a great place to start if you're just getting started with microcontrollers. Here's how to run the [examples](https://github.com/jgillick/ThunderPack/tree/master/examples/Arduino).

## Software Prerequisites 
* [Arduino](https://www.arduino.cc/en/Main/Software)
  * Then install [STM32 Cores](https://github.com/stm32duino/wiki/wiki/Getting-Started) in Arduino.
* [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)

ℹ️Mac users: There is a known issue with installing STM32CubeProgrammer on mac. You'll likely need to install it through your terminal application. [more info](https://community.st.com/s/question/0D50X00009XkWmr/install-stm32cubeprogrammer-on-mac-osx-fails-hangs-at-step-6-of-8)

## Setup

1. Open the [Blink.ino](https://github.com/jgillick/ThunderPack/tree/master/examples/Arduino/Blink) exmaple file in your arduino application.
2. Select the ThunderPack board in the Tools menu:
   * Board: Generic STM32L0 series 
   * Board part number: ThunderPack
   * Upload method: STM32CubeProgrammer (DFU)

# All others (STM32Cube, libopencm3, ChibiOS)