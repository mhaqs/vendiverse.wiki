# Vendiverse MDB Module

MDB is a serial asynchronous multi drop bus protocol. It communicates with 9 data bits, one start and one stop bit over 9600 baud rate. OPZ does not have a hardware 9 bit UART nor Atmega AVRs does it. In order to implement 9 Bit Serial, a software serial library is used on Atmega328 AVR. Atmega328 is responsible for low level communication with MDB Payment devices and send human readable data to OPZ over hardware UART.

Below you can find Arduino INO file to upload to an Atmega328 AVR. Please make sure you use the special Software Serial library which is tweaked in timing to reliably communicate over MDB at 9600 baud rate.

MDB Module Software

| File                | Remarks                                 | Download Link                                                                                          |
| ------------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| MDB.HEX             | Compiled MDB Project File               | [MDB.HEX](https://raw.githubusercontent.com/mhaqs/vendiverse/master/MDB/MDB.hex)                       |
| MDB.INO             | Arduino Project File for MDB Controller | [MDB.INO](https://raw.githubusercontent.com/mhaqs/vendiverse/master/MDB/MDB.ino)                       |
| SoftwareSerial9.cpp | Software Serial C++ Library             | [SoftwareSerial9.cpp](https://raw.githubusercontent.com/mhaqs/vendiverse/master/MDB/SoftwareSerial9.h) |
| SoftwareSerial9.h   | Software Serial C++ Library Header File | [SoftwareSeiral9.h](https://raw.githubusercontent.com/mhaqs/vendiverse/master/MDB/SoftwareSerial9.h)   |

Current version of MDB Controller supports bill validator and coin acceptor (Tested with MEI Coin acceptor and Bill Validator). Cashless payment will be available once tested with a device. (Waiting for a Nayax Cashless Payment Device to be delievered)
