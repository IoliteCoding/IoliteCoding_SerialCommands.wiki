# Getting started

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

## Registering the callbacks



