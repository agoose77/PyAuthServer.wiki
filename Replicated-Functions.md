# Introduction
RPC calls (or replicated function calls) allow the system to invoke a code fragment on a remote target. The system does not permit executing raw code strings.

RPC calls, as a member of the replication system, _cannot be used outside of classes that subclass Replicable_

## Replicated Function Definition
First we must import an enum from the network library
```python
from network.enums import Netmodes
```

Now we create a typical function
```python
def print_string(string):
    print(string)
```

Let's tell the library what type of data string is
```python
def print_string(string: str):
    print(string)
```

And let's ask it to send this to the server, or execute it directly if called on the server
```python
def print_string(string: str) -> Netmodes.server:
    print(string)
```

We might also want to ensure the server receives this
```python
from network.annotations.decorators import reliable

@reliable
def print_string(string: str) -> Netmodes.server:
    print(string)
```

We can tell the network system how large a string we are sending, which is assumed 255 characters unless we specify otherwise. This helps save bandwidth, but it must always be greater than or equal to the maximum characters the string will consist of
```python
def print_string(string: (str, {'max_length': 2048})) -> Netmodes.server:
    print(string)
```

Alternatively, a more explict TypeInfo object can be created
```python
from network.replication import TypeInfo 

def print_string(string: TypeInfo(str, max_length=2048)) -> Netmodes.server:
    print(string)
```

Sometimes, you may wish to inherit the Replicated Function, but change a parameter in the type information for an argument. We can use a `Pointer` instance to bind RPC parameters to the class for each class that inherits the RPC call.

This will look for an attribute named message_length in every class which has this function definition (including the implementing class).
```python
from network.replication import Pointer

length_marker = Pointer("message_length")

class RPCObj(Replicable):

    message_length = 2048

    def print_string(string: (str, {'max_length':length_marker})) -> Netmodes.server:
        print(string)
```
This behaviour is supported recursively, provided the pointer is defined inside a `TypeInfo` object (for children)

## Behaviour of Replicated Functions
Invoking an RPC call on the same network target that it is defined for _will call the function locally_. Otherwise, the arguments of the function are packed and sent to the remote peer.

There are some criteria that govern if the latter step takes place, or _whether the function is simply dropped_:

1. If the network object that the method is executed for is not a child of the connection network object, the call is not packaged.
1. If the recipient doesn't have authority to execute the function, it will not be unpacked.
1. If an error occurs whilst executing the function, an error message is logged on the side of execution and the program continues normally.
1. If the function defines return arguments, they are simply ignored.