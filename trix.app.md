
# trix.app

The `trix.app` package is under construction and growing. It provides
application-level service such as:

* Command line handlers (cline)
* Config reading/editing with JConfig
* Console (command-line) interactive user interface
* Event classes
* Plugins




## trix.app.cline

The `cline` package provides a simple way to minimize clutter in a
__main__.py file.

Here's all the code in the trix/__main__.py:
```
from .app.cline import *
if __name__ == '__main__':
	cline.handle()
```

The cline base class distributes commands entered from the command
line to the cline subclass with a matching module name, so to add
new commands for handling by trix, simply write a new cline handler
and add it to the app.cline package.


To list available commands try:

```
$ python3 -m trix help
```

Append an item from the "help" list to see details.
```
$ python3 -m trix help version
```

Of course, executing a command line item is just the same as though
they were all packed into the __main__.py file.
```
python3 -m trix help portscan
```





## trix.app.jconfig

The jconfig.JConfig class can help you create, read, edit, and save 
configuration files in JSON format. JConfig reads default app config
files in either AST or JSON format, but always saves files as JSON.
This allows us to place comments in the static default config files
that come with the package.


```python3
from trix.app.jconfig import *

# pass affirm='touch' when creating a new config file
c = JConfig('test.conf', affirm='touch')

# c.obj shows the config object's current value - it's an empty dict
c.obj

# use set to add a new configuration value "x"
c.set('x', [])
c.obj

# to discover what keys are available in an existing config file,
# use the `self.keys` property.
c.keys

# to edit the existing 'x' value, first select the 'x' item...
c.select('x')

# use the `sel` property to see what's in the selected object
c.sel

# use add to add items to the sel list
c.add(0,"fox")
c.add(1,"hound")
c.sel

# the first item in add is the index for list insertion
c.add(0,"granny")
c.sel

# to remove granny...
c.rmv(0)
c.sel

# save the file in its current state
c.save()

```





## trix.app.console

Console provides a (command-line) interactive user interface. Try
the "help", "plugins", and "wrappers" commands to see what's 
available.

NOTE: The "dir" plugin acts directly on commands entered in the
console. Try cd and ls to explore the file system.

```
from trix.app.console import *
c = Console()
c.console()
```





## trix.app.event

Events defined in the app package include:

 * Event    : The basic event class - accepts *args and **kwargs
 * TextEvent: Parses a line of text - first word is command, the rest
              are arguments.
 * LineEvent: Parses lines with scanner so that "quoted strings",
              dicts, and lists can be accepted as arguments.


##### Event

The constructor for the Event class accepts *a, as many args as 
needed, and **k, as many keyword args as needed to handle processing
of the event and creation of a reply.

The Event class defines the following properties:

* argc       : returns int, the number of arguments
* argv       : returns a list of args as given
* argvc      : returns list with all string args in uppercase
* argvl      : returns list with all string args in lowercase
* dict       : returns a dict showing all property name/values
* error      : get/set
* kwargs     : keyword args as given to the constructor
* processtime: time in microseconds from event creation to reply
* reply      : the event reply as set by the event handler
* requesttime: the time (in microseconds) the event was created
* replytime  : the time (in microseconds) the reply was set


The Event class defines the following methods:

`arg(i, default=None)`
return arg at offset `i`, or default.

`display()`
display self.dict in JSON display format.


##### TextEvent

TextEvent's constructor accepts one argument: a line of text, which
is split into arguments that are then passed directly to Event's 
constructor. This is useful for processing events given as simple
command line entries.

TextEvent adds one additional property:
* text - the line of text, as given to the constructor


##### LineEvent

The LineEvent constructor is also geared toward command line entries,
but it's processing is more complex. Rather than simply splitting the
text given to the constructor, LineEvent uses the `data.scan.Scanner`
class to split lines so that "quoted text" and the representations of
structures such as dict and list taken as individual arguments even
if they contain spaces.

    
    >>> from trix.app.event.cli import *
    >>> e = LineEvent("command {'dict': [1,2,3]}")
    >>> e.argv[0]
    'command'
    >>> e.argv[1]
    {'dict': [1, 2, 3]}
    




## trix.app.plugin

Plugins defined in the app package include:
 * Calc : Calulates equation results and temperature conversions 
          such as f2c and c2f. Also converts to and from b64, b32,
          and b16 encoding. (Append d to the command to decode.) 
 * Dir  : Handles commands cd (change directory), ls (list), and
          path (list current directory)




