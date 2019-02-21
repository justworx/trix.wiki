
# Command line Handling and `app.cline`

The `trix` package implements command-line handling in such a way as
to allow for easy passage of program parameters. Arguments, keyword
args, and flags are split into three separate data structures and are
made available to `cline` subclasses by the `app.cline` module. All
the developer need do is create a subclass of `cline` - named after
the text of the command to be implemented - and code the handling of
that command in the subclasses' __init__() method. The `cline` class
also implements help display, listing all available modules in the
cline package, or printing __doc__ for a specified subclass.

Enter the following example in your terminal and a list of available
command-line commands is printed.

```
python -m trix help

```

    Available commands:
     - launch
     - http
     - version
     - portscan


Append a command and it's help message, taken from the sepecified 
class's __doc__ string, is printed.

```
python -m trix help version

```

    Help for: version
    
        Print version information.
    


## About `trix` Command-line arguments

All command line arguments are separated into three structures.

The `cline.kwargs` property contains a dict populated by values taken
from all command-line args that are prefixed with two dash characters,
(eg, --key=value).

The `cline.flags` property returns a string containing all characters
in arguments prefixed with a single dash. For example, a command line
containing -f -la -g would result in cline.flags being 'flag'. The
same `cline.flags` would result of -flag or -f -l -a -g.

Any other command-line arguments are stored, in the order they appear,
in the list returned by the `cline.args` property.


## Implementing a Command-line Handler

To create your own command-line handler, subclass the `trix.app.cline`
class and handle the command from your subclass's `__init__()` method.

If you want to implement help for the command, be sure to do that in
the help doc for your cline subclass.

```python3
from .. import *
class greetall(cline):
  """Send a cordial greeting to the entire planet."""
  
  def __init__(self):
    print ("Hello, World!")

```

Note that the module defining command-line handlers must be placed 
in the `trix.app.cline` subpackage, and that the module name and class
name must match the command name.

