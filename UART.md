# UART Driver
This is a guide for using the UART driver in your program. This guide contains basic usage instructions for the UART driver and an API reference for the driver. The following is a quick summary of the attributes of the driver:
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

### Instantiating a UART object

To use these features is fairly simple. First, you must instantiate a UART object like so:

`SatLib::UART Serial(uint8_t eUSCI_A_Number, RingBuffer<uint8_t> * TxBuffer, RingBuffer<uint8_t> * RxBuffer);`

For example, to initialize the backchannel UART on the MSP430FR5994 launchpad, you need to construct a UART object like so:

 `uint8_t TxBufferInternal[64];`

 `uint8_t RxBufferInternal[64];`

 `RingBuffer<uint8_t> RxBuffer(RxBufferInternal, (size_t)64);`

 `RingBuffer<uint8_t> TxBuffer(TxBufferInternal, (size_t)64);`

 `SatLib::UART Serial(0, &TxBuffer, &RxBuffer);`

This initializes the UART object by telling it what module to use and gives it memory to work with. After this you must call begin() to initialize the eUSCI_A hardware.

**Additionally, you must make sure that the 'IRQHandler()' function is called in the appropriate interrupt function for this library to work.**

### Initializing the Hardware

`Serial.begin(115200, UCSSEL__SMCLK, 4000000);`

The above code sets the Serial port to 115200 baud and sets the source clock to the SMCLK, which is running at 4 MHz (4000000 Hz). If you want to check that the above line has succeeded, it returns `SatLib::UART::UART_ERROR::NO_ERR` upon completion if the hardware was successfully set. Otherwise it returns `SatLib::UART::UART_ERROR::eUSCI_UART_CONFIG_ERR` for invalid settings.

After the Serial port has been initialized, and the RTOS has been started by calling `vTaskStartScheduler()`, all of the functions in the following section can be called.

## API Reference

**`size_t available()`**

**Complexity:** O(1)

**Blocking:** Non-blocking

This function returns how many bytes are available to be read using the read() functions.

_________________________________________

**`void clear()`** 

**Complexity:** O(1)

**Blocking:** Non-blocking

This function clears the RxBuffer. Note: this does not actually set the memory in the Rx Buffer to zero, it just resets the head and tail of the ring buffer.

_________________________________________

**`void end()`**

**Complexity:** O(1)

**Blocking:** Blocks if there are any tasks waiting on transmissions to finish or waiting for characters to be received. This is to prevent hangs from occurring.

Resets the UART port and pins to the state that they were in at startup. Also resets the object to it's initial state. Useful for changing baudrate settings before low power modes are entered.
_________________________________________

**`uint32_t getBaud()`**

**Complexity:** O(1)

**Blocking:** Non-blocking

This function returns the current baudrate of the UART port.

_________________________________________

**`void IRQHandler()`**

**Complexity:** O(1)

**Blocking:** Non-blocking

This function is the interrupt handler for UART. Must be called inside the appropriate eUSCI_A interrupt.

_________________________________________

**`uint8_t read()`**

**Complexity:** O(1)

**Blocking:** Non-blocking

Reads a single byte from the UART port. Do not use this function if there are no bytes in the port since it's behavior is undefined in that case.

_________________________________________

**`size_t read(uint8_t * buf, size_t size)`**

**Complexity:** O(n) where n is the number of bytes available

**Blocking:** Non-blocking

Reads at most `size` bytes from UART into the array stored at `buf`. If the number of bytes available is less than `size`, it reads in only the number of bytes available. Returns the number of bytes read into `buf`.

_________________________________________

**`size_t txBytesWaiting()`**

**Complexity:** O(1)

**Blocking:** Non-blocking

Returns the number of bytes still waiting to be sent over UART.

_________________________________________

**`UART_ERROR waitOnRx(int32_t msToWait = -1)`**

**Complexity:** O(1)

**Blocking:** Blocks unless there are already bytes available to read.

Blocks a task for, at most, `msToWait` milliseconds, pending new characters coming in from UART. Wakes the task after a single character is received. If `msToWait` is negative this function blocks the task indefinitely. `msToWait` defaults to `-1` causing this function to wait indefinitely if no arguments are provided. Only one task can call this function at a time. Returns `TASK_ALREADY_WAITING` if there is already a task waiting to receive bytes, returns `TIMEOUT_ERR` if the timer expires before characters are received, or returns `NO_ERR` if characters were received before the timeout.

_________________________________________

**`UART_ERROR waitOnTx(int32_t msToWait = -1)`**

**Complexity:** O(1)

**Blocking:** Blocks unless there is no transmission occurring when the function is called.

Blocks a task for, at most, `msToWait` milliseconds, waiting for a completed transmission. Wakes task after the TxBuffer is emptied. If `msToWait` is negative this function blocks the task indefinitely. `msToWait` defaults to `-1` causing this function to wait indefinitely if no arguments are provided. Only one task can call this function at a time. Returns `TASK_ALREADY_WAITING` if there is already a task waiting to receive bytes, returns `TIMEOUT_ERR` if the timer expires before characters are received, or returns `NO_ERR` if characters were received before the timeout.

_________________________________________

**`UART_ERROR write(uint8_t c)`**

**Complexity:** O(1)

**Blocking:** Non-blocking

Writes a single byte to the UART port. Returns `BUF_FULL_ERR` if the buffer is full when the function is called, otherwise returns `NO_ERR`.

_________________________________________

**`size_t write(uint8_t* buf, size_t size)`**

**Complexity:** O(n) where n is equal to size or the amount of space left in the tx buffer, whichever is smaller

**Blocking:** Non-blocking

Writes at most `size` bytes from an array stored at `buf`. Writes until the TxBuffer is full. Returns the number of bytes actually written to UART. This function can complete before all the bytes are written over UART, to block until all bytes have been written to the UART port call `waitOnTx()`.

## Planned Features

1. Will add optional mutex functions to the UART class, allowing tasks to arbitrate control over the peripheral.
2. Will add the ability to set parity settings, bit order and character size.
3. Will add the ability to register a callback function for parity errors.
4. Will fix the bug that requires you to wait for previous writes to complete before writing again.