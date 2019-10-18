# UART Driver
This is a guide in using the UART driver in your program. This guide contains basic usage instructions for the UART driver and an API reference for the driver. The following is a quick summary of the attribute of the driver:
 * **Thread Safety:** This class is not thread-safe, objects should be mutex protected.
 * **Interrupts:** Uses the Rx and Tx interrupts for the eUSCI_A modules. **DO NOT CALL ANY FUNCTION EXCEPT IRQHandler() FROM AN INTERRUPT!**
 * **Known bugs:** Currently, there is a bug where writing while there is a message being written results in a cutoff message. Use the waitOnTx() function before each write to ensure that no messages are cutoff until this is fixed.
 * **Errata:** There is currently no support for parity bits or different bit orderings. Currently, only the baudrate and source clocks can be set. Additionally, on some MSP430s the clocks cannot wake up fast enough from LPM2, LPM3 or LPM4 to receive the first character correctly if the baudrate is set to 115200. This has not been extensively tested.

**_More coming when I get more time to write..._**