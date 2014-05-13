# Introduction
The Signal system offers the ability to pass messages between systems and subsystems. 

# Defining a Signal
First, we must import the necessary classes from network
`from network.signals import Signal`

Now we define our Signal type. Typically they don't need to have a class body
```python
class ExampleSignal(Signal):
    pass
```

# Listening for a Signal
When Signals are invoked they have two different targets. Global listeners (do not need context) are invoked. Then, contextual listeners are invoked if targeted directly.

All listeners can optionally accept the context (target) and Signal type (signal) arguments, but context listeners cannot be invoked without passing the context argument.

So, to define a Signal listener, we first must import some machinery from the network library
`from network.signals import SignalListener`

Now we define our listener class
```python
class ExampleListener(SignalListener):
    pass
```

Let's listen for our signal. We'll first require it to be invoked for our class instance
```python
class ExampleListener(SignalListener):
    
    @ExampleListener.global_listener
    def listener(self):
        print("Invoked Signal!")
```

Now let's ask our class to register its events, and then update the Signal Graph to include the listener in its subscribers


```python
class ExampleListener(SignalListener):
    
    @ExampleListener.global_listener
    def listener(self):
        print("Invoked Signal!")

listener = ExampleListener()
listener.register_signals()

# Update Signal graph with changes
ExampleSignal.update_graph()

# Optionally, call the superclass to update all child event graphs
Signal.update_graph()
```

Now let's test our Signal invocation
```python
ExampleSignal.invoke()

>> Invoked Signal!
```

However, sometimes we might want to listen for Signals _only if they target our listener_. To do this, we register as a _context listener_

```python
class ExampleListener(SignalListener):
    
    @ExampleListener.listener
    def listener(self):
        print("Invoked Signal!")
```

Now to invoke our listener as well as the previous example, we must define the _invocation target_

```python
ExampleSignal.invoke(target=listener)

>> Invoked Signal!
```

We might also want to ask for the target if we are a global listener. Simply defining the "target" argument in the listener function will suffice to have it provided by the Signal.

We can also request the Signal class that invoked the listener. This is useful when signals are nested

```python
class OtherSignal(Signal):
    pass


class ExampleListener(SignalListener):
    
    @OtherExample.global_listener
    @ExampleListener.global_listener
    def listener(self, signal):
        print("Invoked Signal: {}!.format(signal)")

listener = ExampleListener()
listener.register_signals()

Signal.update_graph()
```

And testing our Signals
```python
ExampleSignal.invoke()
>> Invoked Signal: <class 'ExampleSignal'>!

OtherSignal.invoke()
>> Invoked Signal: <class 'OtherSignal'>!
```

## Signal Context
Context defines whether a Signal is a global signal or whether it concerns a specific object. Global listeners _are always invoked_, whilst contextual listeners _require the target argument to be provided, and not None_. Optionally, the Signal type (class) can be provided as an argument to the listener if it asks for it.

## Signal Listener ID
The `SignalListener` class can be used as a means of automating the Signal subscription process within a class; inherit from `SignalListener` and call `self.register_signals()`. This sets the listener ID as the class instance.

# Parenting Signal listeners
Signal listeners can be invoked if they are chained to another listener that is targeted. Therefore, parenting is supported only for context listeners. One potential caveat is that the user may chain listeners that don't accept the target (context) argument and context could be confused. Therefore, it is best that wherever parenting is established, to explicitly accept the context argument, or perform an assertion to catch potential errors.

`SpecificSignal.set_parent(self, parent)`
`SpecificSignal.remove_parent(self, parent)`

If a parent is notified that a Signal it was listening for has been invoked, any registered Children will receive this invocation notification too.

If you subclass the `SignalListener `class, the provided methods `register_child` and `unregister_child` accept a `greedy` argument which will also register the child class signals to the parent, which means that it can extend the number of signals a parent will be notified for. However this is only useful for the child; the parent must define a listener itself in order for it to be notified itself.

# Footnote
Listening for Signals from Signal base class will result in every Signal that is invoked triggering the listener function. This does not occur in reverse (if you invoke signal directly).