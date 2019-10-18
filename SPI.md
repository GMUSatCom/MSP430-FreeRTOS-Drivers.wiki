# SPI Peripheral Library
This is a guide for using the SPI driver for your program. This guide contains basic usage instructions for the SPI driver and an API reference for the driver. The following is a quick summary of the attributes of the driver.
* **Thread Safety:** This class is not thread-safe, objects should be mutex protected.
* **Interrupts:** This class uses DMA instead of interrupts to enable fast communication at low power. It is possible to call read and write from an ISR, but it isn't possible to call transfer from an ISR. We advise that you not use any of these functions in an ISR.
* **RTOS Errata:** The RTOS must be running before you call any of the functions in this driver.
* **Known Bugs:** None that we are aware of currently. Submit any bug reports as issues.
* **Errata:** None that we know of.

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

## Transaction Model
The SPI driver breaks up communication into a series of transactions between the master and slave. Transactions themselves are broken up further into a series of transfers. For example, to send data over a radio one might do the following:
1. Begin a transaction with the radio.
2. Transfer the data you want to send to the radio.
3. Read back the data you want to receive from the radio.
4. Repeat steps 2 & 3 until some condition is satisfied.
5. End the transaction.

Importantly, this can be done for any number of sensors provided that enough slave select pins are available. SPI transfer settings are set on a per-transaction basis, so different sensors with different data rates and settings can be used on the same SPI port.

## Starting a Transaction
To start a transaction, simply call the following function with the appropriate settings.
`beginTransaction(uint8_t * TxBuffer, size_t TxSize, uint8_t * RxBuffer, size_t RxSize, SPI_Settings settings = SPI_MODE0, msToWait = -1)`

More complete documentation on this function is provided in the API reference section of this page, but this function does the following three things:
1. It reserves DMA channels for use
2. It points the DMA channels to TxBuffer and RxBuffer
3. It configures the SPI port according to the settings specified in `settings`.

## Transferring data
Data that is to be sent over SPI is first written to the the TxBuffer provided to `beginTransaction()` using the `write` functions. Once the data packet you wish to transfer is written to the buffer, the user can then initiate the transfer by setting the slave select pin high or low and calling `transfer()`. After the transfer complete, the user can read the data written to it by the SPI slave by calling the `read` functions. These steps can be repeated any number of times.

**Note:** To prevent erroneous writes to the slave, it may be a good idea to assert the slave select pin immediately before transfer is called, and reset it immediately after it returns.

## Ending a Transaction
After your code has completed transferring to that specific sensor, call `endTransaction()` to reset the port to its initial state so that a new transaction can be begun. Calling `endTransaction()` also surrenders possession of the DMA channels should any other peripheral need them.