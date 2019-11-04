# SPI Peripheral Library
This is a guide for using the SPI driver for your program. This guide contains basic usage instructions for the SPI driver and an API reference for the driver. The following is a quick summary of the attributes of the driver.
* **Thread Safety:** This class is not thread-safe, objects should be mutex protected.
* **Interrupts:** This class uses DMA instead of interrupts to enable fast communication at low power. It is possible to call read and write from an ISR, but it isn't possible to call transfer from an ISR. We advise that you not use any of these functions in an ISR. In order for this to work properly, the DMA_IRQHandler() function must be called by the DMA IRQ since we use the IRQ to tell when transfers complete.
* **RTOS Errata:** The RTOS must be running before you call any of the functions in this driver.
* **Known Bugs:** None that we are aware of currently. Submit any bug reports as issues.
* **Errata:** On some MSP430s, configuring the pins causes them to briefly go high before the transaction starts. This should not cause issues with sensors or other devices though since this happens very briefly and does not imitate an SPI transaction.

## General Principle of Operation
The goal of this driver was to enable the following features, listed in order of priority:
1. Enable SPI configuration in a generic way regardless of what MSP430 is being used.
2. Enable SPI to work up to 1/2 the clock speed of the MCLK.
3. Enable sharing the DMA channels with other peripherals.
4. Work in low power modes.

All of the above work for eUSCI_A modules, but support for eUSCI_B is still in development. Currently only SPI Master mode is supported.

## Instantiating a SPI object
The constructor for the SPI class is as follows:

`SatLib::SPI::SPI(ModuleType type, uint8_t moduleNumber)`

Where `type` can be either `ModuleType::A` or `ModuleType::B` and `moduleNumber` can be the number of any eUSCI_A/B module present on the MCU.

### Transaction Model
The SPI driver breaks up communication into a series of transactions between the master and slave. Transactions themselves are broken up further into a series of transfers. For example, to send data over a radio one might do the following:
1. Begin a transaction with the radio.
2. Write data that you want to send to the radio using the `write()` functions.
3. Set the slave select pin.
4. Transfer the data you want to send to the radio using `transfer()`.
5. Unset the slave select pin.
6. Read back the data you want to receive from the radio using the `read()` functions.
7. Repeat steps 2 - 6 until some condition is satisfied.
8. End the transaction.

Importantly, this can be done for any number of sensors provided that enough slave select pins are available. SPI transfer settings are set on a per-transaction basis, so different sensors with different data rates and settings can be used on the same SPI port.

### Starting a Transaction
To start a transaction, simply call the following function with the appropriate settings.
`beginTransaction(uint8_t * TxBuffer, size_t TxSize, uint8_t * RxBuffer, size_t RxSize, SPI_Settings settings = SPI_MODE0, msToWait = -1)`

More complete documentation on this function is provided in the API reference section of this page, but this function does the following three things:
1. It reserves DMA channels for use
2. It points the DMA channels to TxBuffer and RxBuffer
3. It configures the SPI port according to the settings specified in `settings`.

### Transferring data
Data that is to be sent over SPI is first written to the the TxBuffer provided to `beginTransaction()` using the `write` functions. Once the data packet you wish to transfer is written to the buffer, the user can then initiate the transfer by setting the slave select pin high or low and calling `transfer()`. After the transfer complete, the user can read the data written to it by the SPI slave by calling the `read` functions. These steps can be repeated any number of times.

**Note:** To prevent erroneous writes to the slave, it may be a good idea to assert the slave select pin immediately before transfer is called, and reset it immediately after it returns.

### Ending a Transaction
After your code has completed transferring to that specific sensor, call `endTransaction()` to reset the port to its initial state so that a new transaction can be begun. Calling `endTransaction()` also surrenders possession of the DMA channels should any other peripheral need them.

## API Reference
**`SPI(ModuleType type, uint8_t moduleNumber)`**

**Complexity:** O(1)

**Blocking:** Non-blocking

Create an SPI port on module eUSCI_`type``moduleNumber`. For example, instantiating an object like this: `SatLib::SPI SPI0(SatLib::SPI::ModuleType::B, 2);` creates a SPI object that controls eUSCI_B2.

__________________________________________

**`TransactionError beginTransaction(uint8_t * TxBuffer, size_t TxSize, uint8_t * RxBuffer, size_t RxSize, SPI_Settings settings = SPI_MODE0, int16_t msToWait = -1)`**

**Complexity:** O(1)

**Blocking:** Will block if the DMA channels requested in SPI_Settings are not available. Blocks for a maximum of 2*`msToWait` milliseconds if msToWait is positive. If msToWait is negative, it blocks indefinitely until the DMA channels are free.

Initializes the SPI port and it's DMA channels according to the `settings` provided. Four default settings are already provided to enable users to quickly configure the SPI port for commonly used SPI Modes. Those default settings are `SPI_MODE0`, `SPI_MODE1`, `SPI_MODE2`and `SPI_MODE3`. The settings correspond to the commonly accepted SPI Modes found [here](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface#Clock_polarity_and_phase) and initialize the port to run at half the speed of the SMCLK.

This function can block if the DMA ports requested in the SPI_Settings struct are not available when the function is called. If `msToWait` is positive, the function will block for at most `msToWait` milliseconds. If `msToWait` is negative, the function will block indefinitely until the DMA channels are available.

This function returns `NO_ERR` upon successful initialization, returns `UNSUPPORTED_FEATURE` upon the use of features currently in development and returns `FREQ_TOO_HIGH` if the clock speed exceeds half of the source clock speed. If either DMA channel requested is not free and the msToWait timer expires, it returns `RX_DMA_NOT_FREE` and `TX_DMA_NOT_FREE` respectively. **NOTE:** in the future, this library will be updated to only return `FREQ_TOO_HIGH` if the speed exceeds half the MCLK speed.

For more information on the SPI_Settings struct look below.

__________________________________________

**`void endTransaction()`**

**Complexity:** O(1)

**Blocking:** Blocks pending the completion of any transaction currently occurring.

This function resets the SPI port's configuration and releases the DMA channels for use by other peripherals. After this function returns, you can call begin again to use different SPI settings if desired. Neither the read or write buffer is can be considered valid after this function has been called.

__________________________________________

**`uint8_t read()`**

**Complexity:** O(1)

**Blocking:** Non-blocking

This function returns a byte that was read from the SPI port during the last transfer. The results of this function are only valid immediately after a call to transfer().

__________________________________________

**`size_t read(uint8_t* bytes, size_t bytesToRead)`**

**Complexity:** O(n)

**Blocking:** Non-blocking

This function reads at most `bytesToRead` bytes into `bytes`. If there are less bytes available than `bytesToRead`, it returns the number of bytes read.

__________________________________________

**`void transfer()`**

**Complexity:** O(1)

**Blocking:** Blocks until the transfer is done.

This function initiates a transfer and then blocks the calling task until the transfer is complete.

__________________________________________

**`bool write(uint8_t byte)`**

**Complexity:** O(1)

**Blocking:** Non-blocking

This function writes a byte to the TxBuffer. Returns true if there is space in the buffer to write it and false if the buffer is full.

__________________________________________

**`size_t write(uint8_t * bytes, size_t size)`**

**Complexity:** O(n) where n is bytesToRead or the number of spaces left in the buffer, whichever is smaller.

**Blocking:** Non-blocking

This function writes at most `size` bytes from `bytes` to the TxBuffer. Returns the number of bytes actually written

### SPI Data Types

**`ModuleType`**

**Size:** 2 bytes

**Allowed Values:** `ModuleType::A` or `ModuleType::B`

__________________________________________

**`ClockPolarity`**

**Size:** 2 bytes

**Allowed Values:** `ClockPolarity::LOW` or `ClockPolarity::HIGH`

__________________________________________

**`BitOrder`**

**Size:** 2 bytes

**Allowed Values:** `BitOrder::MSB` or `BitOrder::LSB`

__________________________________________

**`Role:`**

**Size:** 2 bytes

**Allowed Values:** `Role::MASTER` or `Role::SLAVE`

**Note:** only master is currently supported.

__________________________________________

**`CharacterSize`**

**Size:** 2 bytes

**Allowed Values:** `CharacterSize::BITS8` or `CharacterSize::BITS7`

__________________________________________

**`ClockPhase`**

**Size:** 2 bytes

**Allowed Values:** `ClockPhase::CPHA_1` or `ClockPhaes::CPHA_0`

__________________________________________

**`SPI_Settings`**

**Size:** 18 Bytes including alignment padding

**Data Members:**

* `int clockSelect`: Allowed values are UCSSEL__SMCLK, UCSSEL__ACLK, UCSSEL__MCLK or any other sources available on your MSP430.

* `unsigned int ClockDivisor`: This is the prescalar for the selected clock. The SPI datarate is equal to the source clock frequency divided by `ClockDivisor`. The minimum value is 2.

* `ClockPolarity polarity`: The polarity of the clock. Takes effect after the first call to `transfer()`.

* `ClockPhase phase`: The phase of the clock. Takes effect after the first call to `transfer()`.

* `BitOrder order`: The order bits are sent over SPI. Either most significant bit first or least significant bit first.

* `Role role`: Whether the MSP430 is the maste or the slave.

* `CharacterSize chSize`: Are characters 7 or 8 bits in length.

* `uint8_t DMARxChannel`: The DMA channel used for reading. Allowed values are 0-3. Some MSP430s have up to 8 DMA channels, of which any given eUSCI_A module is able to use 4 of them. Setting this value to 0 causes `beginTransaction()` to select the lowest possible DMA channel for use, setting it to 1 causes it to pick the second lowest and so on. Lower DMA channel numbers have higher priorities, so generally speaking lower channel numbers are better.

* `uint8_t DMATxChannel:` The DMA channel used for writing. Allowed values are 0-3. Some MSP430s have up to 8 DMA channels, of which any given eUSCI_A module is able to use 4 of them. Setting this value to 0 causes `beginTransaction()` to select the lowest possible DMA channel for use, setting it to 1 causes it to pick the second lowest and so on. Lower DMA channel numbers have higher priorities, so generally speaking lower channel numbers are better.

## Planned Features

* The ability to automatically transmit a certain number of dummy bytes after written bytes. This should allow the user to save space by reducing the size of the TxBuffer. 

* Mutex functions to protect the SPI port.

* SPI slave mode support.

* eUSCI_B support.