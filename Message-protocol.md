Every piece of the message is made out of a byte (8 bits).  
Although the conversion from and to hexadecimal values is not always that easy, it is often used by applications as Visual Studio Code 
to allow sending data to the serial port.  
If we just sent text, this will be translated to the byte representation of that character (ASCII) even if it is a decimal number.  
For example 0 -> 9 is in ASCII: 48 -> 57.

In the commands we will use the whole byte, not the ASCII representations.  
The minimum value of a byte is 0 and the maximum is 255.  

The whole command is wrapped between a start byte and a stop byte:
|  128  | 64    | 32    | 16    | 8     | 4     | 2     | 1     | Decimal | Hex   |   |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :-----: | :---: | :---: |
| 1     | 1     | 1     | 1     | 1     | 1     | 1     | 0     | 254     | 0xFE  | Start |
| 1     | 1     | 1     | 1     | 1     | 1     | 1     | 1     | 255     | 0xFF  | Stop  |

This means that 0xFE and 0xFF cannot be used as a value in the message.

### Structure of a command

As said, the command start with 0xFE. Next is a byte witch provides the total length of the command without the start, stop and length byte.
Followed by the address of the command, the data and finally 0xFF as the stop byte.  
Lets map this out:

| Start | Message length | address | data1 | stop  |
| :---: | :------------: | :-----: | :---: | :---: |
| 0xFE  | 0x02           | 0x0A    | 0x7C  | 0xFF  |

> * 0xFE -> start byte
> * 0x02 -> message length
> * 0x0A -> command n° 10 address
> * 0x7C -> some data (0x7C is '|' in ASCII)
> * 0xFF -> stop bit

In this example the message length is 2 (0x02 in hex): 1 byte for the address and 1 byte for the data.

### Limitations

One of the limitations is that 0xFE and 0xFF cannot be used as a value in the message length, the address or the data.  
So the message length cannot exceed 253 bytes (address & data).  

#### - Impact on the addresses 

The default limit on the addresses is 200 (from 0 - 199). This is already a lot of possible addresses but if for some reason the number of addresses exceeds this number or there are empty spaces in the addresses, it is possible to enlarge the address length (see _todo_).  

Every address byte will count until 199. If the address exceed this, this will overflow in the next byte.  
With 2 address bytes this goes already to 39999.
For example:

* 316 -> minimum 2 address bits -> 0x01 (1) 0x74 (116) -> (1 * 200<sup>1</sup>) + (116 * 200<sup>0</sup>)
* 605 -> minimum 2 address bits -> 0x03 (3) 0x05 (5) -> (3 * 200<sup>1</sup>) + (5 * <sup>0</sup>)
* 456703 -> minimum 3 address bits -> 0x11 (11) 0x53 (83) 0x67 (103) -> (11 * 200<sup>2</sup>) + (83 * 200<sup>1</sup>) + (103 * <sup>1</sup>)




 