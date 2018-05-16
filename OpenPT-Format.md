Draft

## Unpacked data format and Packed dataformat
The OpenPT format can be used in any kind of communication method IR, Radio etc.  The unpacked data format is refereed to as the format before converting it to the transmission format. 

## Unpacked data format

**Header:** A 1 byte header with the bits 10101000 for id number and 10101001..111 for future extensions such as status messages...

**Number:** 4 byte representing a 32bit unsigned integer of the transponder id number.

**Tail:** 1 byte XOR checksum. Includes header.



## Packed data format for 5mhz radio transmission
The format converts every bit to 2 bits. With 11 or 00 representing a 0, and 10 or 01 representing a 1. Choosing 10 or 01 is related to the previous value of the unconverted bit. 
The data is then sent with phase shifts every 4 cycles representing a 1 and no phase shift for 0
Each packet is sent with 2-3ms random delay.

The data to be sent is preceding with at least 1 byte of 0x00. This is for radio turn on and having a bit of radio signal without data in the beginning.

Example signal of id 2345678:
```
00000000000101110111011000000100101110010011110111011001001010111000010110000000000000000000010110010011100
| spin-up || header       || id                                                           ||checksum      |       
```

And output in hex format to enter in openAST or hourglass transponder is: 
 { 0xBB, 0xB0, 0x25, 0xC9, 0xEE, 0xC9, 0x5C, 0x2C, 0x00, 0x00, 0x2C, 0x9C }