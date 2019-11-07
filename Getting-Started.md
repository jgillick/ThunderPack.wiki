The first place to start is to get one of the [examples](/jgillick/ThunderPack/tree/master/examples) running (Blink is a good first one).

There are examples written in a variety of libraries/environments, so what's the difference?

* **Arduino** - A common starting place for hobbyists, artists and those new to programming hardware.
* **ChibiOS** - A compact [real-time operating system](https://en.wikipedia.org/wiki/Real-time_operating_system) which includes threads & it's own hardware abstraction layer.
* **LibOpenCM3** - An open source and comprehensive hardware abstraction layer.
* **STM32Cube** - The default hardware abstraction layer provided by STMicroelectronics, with quite a few lower level APIs.

# Arduino

Arduino is a great place to start if you're just getting started with microcontrollers. Here's how to run the [examples](https://github.com/jgillick/ThunderPack/tree/master/examples/Arduino).

## Software Prerequisites
* [Arduino](https://www.arduino.cc/en/Main/Software)
  * Then install [STM32 Cores 1.8+](https://github.com/stm32duino/wiki/wiki/Getting-Started) in Arduino.
* [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)

ℹ️Mac users: There is a known issue with installing STM32CubeProgrammer on mac. You'll likely need to install it through your terminal application. [more info](https://community.st.com/s/question/0D50X00009XkWmr/install-stm32cubeprogrammer-on-mac-osx-fails-hangs-at-step-6-of-8)

## Setup

Open your Arduino application, and make the following board selections under the Tools menu:

* Board: Generic STM32L0 series
* Board part number: ThunderPack
* Upload method: STM32CubeProgrammer (DFU)

<img src="https://user-images.githubusercontent.com/35894/68361520-016c4f00-00d9-11ea-856d-098a0e5d06cc.png" width="500" />

⚠️ If you do not see those options, make sure that you have [STM32 Cores 1.8+](https://github.com/stm32duino/wiki/wiki/Getting-Started) setup in your Arduino.

## Programming

1. Open the [Blink.ino](https://github.com/jgillick/ThunderPack/tree/master/examples/Arduino/Blink) example file in your Arduino application.
2. Plug your ThunderPack into your computer with a USB cable.
3. Put the ThunderPack in bootloader mode by pressing the tactile button *while* you turn it on. (you should see LED3 & LED4 illuminate)
4. Click Sketch > Upload

![Programming Mode](./images/boolader-mode.png)

Now the program will be compiled and then automatically uploaded to your ThunderPack (this might take a minute). If all goes well, and no errors occur, LED1 should start to blink.

Now try some of the other examples.


# STM32Cube, libopencm3 and ChibiOS

All of these environments use standard development tools. You will need to use your computer's terminal to compile and program to your board.

## Software Prerequisites

* make command
  * Mac: Run `xcode-select --install` in your terminal.
  * Linux: Install [build-essential](https://packages.ubuntu.com/xenial/build-essential)
  * Windows: [make](http://gnuwin32.sourceforge.net/packages/make.htm) or via [cygwin](http://www.cygwin.com/)
* [The ARM gcc toolchain, 7.3.1 or above](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm)
* [dfu-util](http://dfu-util.sourceforge.net/)

## Setup

A couple of the environments rely on github submodules to pull in libraries. Run these commands to make sure you have them:

```bash
git submodule init
git submodule update
```

## Compile

Choose the environment you want to use (STM32Cube, Chibios or libopencm3) and navigate to the `Blink` directory for that environment in your terminal (i.e. [examples/STM32Cube/Blink/](https://github.com/jgillick/ThunderPack/tree/master/examples/STM32Cube/Blink)).

Now run the following command:

```bash
make
```

## Programming

Put the ThunderPack in bootloader mode by pressing the tactile button *while* you turn it on. (you should see LED3 & LED4 illuminate)

![Programming Mode](./images/boolader-mode.png)

Now run the following command:

```bash
make flash
```

When it's done, you should see LED1 start blinking.

⚠️ This command assumes that `dfu-conf` is installed in a standard location. If it is not, edit `Makefile` and set the `DFU_UTIL` variable to the correct program location.