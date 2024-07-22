In [this](https://github.com/IoliteCoding/IoliteCoding_SerialCommands/tree/main/examples/simple_example) example there are 4 commands with various purposes.

## Using the library

Add this to use the library:  
```c++
#include <SerialCommands.h>
```

## Serial stream

Creating an instance of the class is not nessesary, Cmd can be used out of the box.  
`Cmd` uses `Serial` as underlying stream as default. `Cmd.begin(*baudrate*)` will begin the underlying stream.

```c++
void Setup()
{
    Cmd.begin(115200);
}
```

Changing the stream:
```c++
void Setup()
{
    Cmd.init(&Serial1);
    Cmd.begin(115200);
}
```

## Registering the callbacks

Once a command is received, there are different types of callbacks that will be invoked.  
A callback is a function from witch the pointer is stored and and so this function can be executed later on.  
Any command callback must have this signature: `void nameOfTheFunction(int address, byte *data, int messageLength)`.  

* address: will hold the address of the command.
* data: an array with the data for the command.
* messageLenght: the length of the data sinds data is a dynamic array.

### General command

A general function can be used to handle all the incoming commands.  
If a pointer for a general command is set, this will always be executed before specific commands.

```
void setup()
{
    Cmd.setCommand(processAllCommands);
}

void processAllCommands(int address, byte *data, int messageSize)
{
    // Do something amazing with the command.
}
```


