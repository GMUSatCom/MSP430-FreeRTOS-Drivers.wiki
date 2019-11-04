# MSP430 FreeRTOS Drivers Wiki

Welcome! This is the home page for GMU SatCom's RTOS-aware MSP430 driver library. On this page you can look at instructions for using this library, or you can follow links to look at guides for the individual drivers in the library.

## Usage Instructions

This library can be used with any build system by copy and pasting it into your existing source directory. The only thing you have to do to make it work is ensure that the "FreeRTOSvX.Y-MSP430/include" folder is added as an include directory to the project. It is recommended that you also add the Driver folder as an include directory too. Be sure that your system compiles all the files in Drivers/ and Drivers/src. **Note:** currently there aren't port files available to enable using this library, in the near future (next few weeks) we will make the MSP430FR5994 & MSP430FR5969 port files available.

## Documentation Links
* General:
   * [FAQ](https://github.com/GMUSatCom/MSP430-FreeRTOS-Drivers/wiki/Frequently-Asked-Questions) (More coming soon...)
   * Basic FreeRTOS tutorial (Coming soon...)
* MSP430 Peripheral Drivers:
   * [UART](https://github.com/GMUSatCom/MSP430-FreeRTOS-Drivers/wiki/UART)
   * [SPI](https://github.com/GMUSatCom/MSP430-FreeRTOS-Drivers/wiki/SPI)
   * I2C (This is unsafe to use in space, so it's low priority to add this)
   * GPIO (Coming soon...)
   * Clock System (Coming soon...)
   * Timers (Coming soon...)
   * RTC (Coming soon...)
   * ADC (Coming soon...)
   * CRC16 (Coming soon...)
   * CRC32 (Coming soon...)
   * AES128 (Coming soon...)
   * AES256 (Coming soon...)
   * Random Number Generator (Coming soon...)
* Sensor Drivers:
   * LSM9DS1 IMU (Coming soon...)
   * Coming soon...
* Memory Drivers:
   * A Deterministic Memory Allocator (Coming soon...)
   * Cypress FRAM IC drivers (Coming soon...)
* Software Drivers:
   * Data Structures:
     * Static Ring Buffer (documentation coming soon...)
     * Static Priority Queue (documentation coming soon...)
   * Algorithms:
     * Forward Error Correction Algorithms (Coming soon...)
* Porting Guides:
   * Writing a Port File (Coming soon...)
   * Porting non-FRAM MSP430s (Coming soon...)