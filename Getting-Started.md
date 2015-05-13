=Importing the library=
To avoid namespace clutter, most modules in the library must be imported directly, rather than using `from network import *`. It is recommended to import specific objects, rather than all members from a namespace, to avoid confusion later on.

First of all, you'll need to establish a client or server:
```python
from network.enums import Netmodes
from network.world_info import WorldInfo

# Setup server
WorldInfo.netmode = Netmodes.server

# Or, setup client
WorldInfo.netmode = Netmodes.client
```

= Use with `game_system` =
Now, importing a blocking game loop might be useful

