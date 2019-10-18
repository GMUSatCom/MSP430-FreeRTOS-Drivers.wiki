# UART Driver
This is a guide in using the UART driver in your program. This guide contains basic usage instructions for the UART driver and an API reference for the driver. The following is a quick summary of the attribute of the driver:
 * **Thread Safety:** This class is not thread-safe, objects should be mutex protected.
 * **Interrupts:** Uses the Rx and Tx interrupts for the eUSCI_A modules. **DO NOT CALL ANY FUNCTION EXCEPT IRQHandler() FROM AN INTERRUPT!**
 * **RTOS Errata:** begin() can be called when the RTOS is not running, but every other function requires the task scheduler to be started before use. 
 * **Known bugs:** Currently, there is a bug where writing while there is a message being written results in a cutoff message. Use the waitOnTx() function before each write to ensure that no messages are cutoff until this is fixed.
 * **Errata:** There is currently no support for parity bits or different bit orderings. Currently, only the baudrate and source clocks can be set. Additionally, on some MSP430s the clocks cannot wake up fast enough from LPM2, LPM3 or LPM4 to receive the first character correctly if the baudrate is set to 115200. This has not been extensively tested.

## General Principle of Operation
The goal with this particular driver was to enable the following features, listed in order of priority:
1. Provide functionality for setting UART settings on any MSP430 in a generic way.
2. Be able to synchronize tasks to UART input/output.
3. To be able to wake-up on input from UART.
4. To be reasonably efficient as far as processing time is concerned.

So far, these have been achieved to varying levels of success. Currently, the library can set the baudrate and the source clock in a generic way provided there is a port file for the MSP430 you are working with. Tasks can wait on characters to be received or wait on sends to complete. Additionally, the MCU can wake-up from LPM1 at 115200 baud and higher, and can wake up from as low as LPM4 at 57600 baud. The library works reliably at 115200 baud when the MCLK is 4 MHz and up. See the planned features section for more information.

To use these features is fairly simple. First, you must instantiate a UART object like so:

`SatLib::UART Serial(uint8_t eUSCI_A_Number, RingBuffer<uint8_t> * TxBuffer, RingBuffer<uint8_t> * RxBuffer);`

For example, to initialize the backchannel UART on the MSP430FR5994 launchpad, you need to construct a UART object like so:

`uint8_t TxBufferInternal[64];`

`uint8_t RxBufferInternal[64];`

`RingBuffer<uint8_t> RxBuffer(RxBufferInternal, (size_t)64);`

`RingBuffer<uint8_t> TxBuffer(TxBufferInternal, (size_t)64);`

`SatLib::UART Serial(0, &TxBuffer, &RxBuffer);`

This initializes the UART object by telling it what module to use and gives it memory to work with. After this you must call begin() to initialize the eUSCI_A hardware.

`Serial.begin(115200, UCSSEL__SMCLK, 4000000);`

The above code sets the Serial port to 115200 baud and sets the source clock to the SMCLK, which is running at 4 MHz (4000000 Hz). If you want to check that the above line has succeeded, it returns `SatLib::UART::UART_ERROR::NO_ERR` upon completion if the hardware was successfully set. Otherwise it returns `SatLib::UART::UART_ERROR::eUSCI_UART_CONFIG_ERR` for invalid settings.

After the Serial port has been initialized, and the RTOS has been started by calling `vTaskStartScheduler()`, all of the functions in the following section can be called.

## API Reference

**_More coming when I get more time to write..._**