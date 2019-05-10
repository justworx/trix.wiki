
# How to use `Runner`

The `trix.util.Runner` class provides methods for managing operations
that repeat a certain task or set of tasks. It makes threading easy
and includes a rich set of convenient management and informational
properties and methods.

The `Runner` class may be run as-is, but it will perform no task that
way. The use of `Runner` consists of overriding it's `io` method (and
potentially other methods, depending on the requirements of the task
to be performed).

Here's a simple (and silly) example of the use of `Runner`.

```python3

from trix.util.runner import *

class HelloForever(Runner):
  def io(self):
    print("Hello!")

hf = HelloForever(sleep=1)
hf.start()

print ("Ctrl-d to exit")

```


#### How NOT to use `Runner`

The `Runner` class isn't really intended to be used, as shown above,
in the interpreter. Rather, it's intended to be used as part of a
multitasking application that can be controlled in one or more of a
variety of methods.

In the example above, the only practical way to exit the `run()` loop 
started in a thread by the `start()` method is to exit the interpreter
by using the Ctrl-d key combination. (The alternative would be to type
`hf.stop()` *really* fast.)

Runner is designed to work, in most cases, in the background - either
implementing threaded portions of an application, as a remote process, 
or possibly as the user interface for a terminal-based application.

The point to take from this is, mostly, that the examples given here
are only given as a means of helping to build an understanding of the
concepts and methods by which `Runner()` should be used.


#### ORISC

The acronym "ORISC" outlines the basic operation of a `Runner` object.
In addition to a variety of convenience features, the `Runner` class 
consists of the following five core methods:

	* open  - Open any necessary files or connections.
	* run   - Start the run loop, which calls `io()` repeatedly.
	* io    - The io method handles input and presents output, or just 
	          repeats some task.
	* stop  - Stop the run method from calling `io()`.
	* close - Handle cleanup. Eg., close any connections/files


To provide clarity regarding the following example, the following
methods should also be described here:

  * start   - starts the `run()` method in a thread
  * active  - (property) returns True after `open()` has been called,
              or False after `close()` has been called.
  * running - (property) returns True after `run()` (or `start()`) has
              been called.


#### Exploring properties and methods

Create a `Runner`, then call its `open()` method to place the object 
in an "active" state. Call the `run()` method to start its operation -
that is, the repeated calling of the `io()` method that occurs until
the `stop()` method is called. The `close()` method sets the "active"
state to False.

Take note, in the example below, of the state changes to the various
properties as a result of a variety of method calls.

NOTE ALSO: We'll use the `start()` method to call `run` in a thread,
           so as to allow continued access to method calls.

```python3

from trix.util.runner import *

r = Runner() # create Runner object `r`

r.active     # False; These properties start False.
r.running    # False
r.threaded   # False

r.start()    # calls `run()` in a thread (so we can keep working here)
             # The `run()` method insures active and running are True
             # The `threaded` property is set when running in a thread

r.active     # True
r.running    # True
r.threaded   # True

r.stop()     # stop running

r.active     # False
r.running    # False
r.threaded   # False

r.open()     # open manually
r.active     # True
r.running    # False
r.threaded   # False

r.close()    # open manually
r.active     # False
r.running    # False
r.threaded   # False

```

In the example above you can see that a newly created `Runner` object
starts with the active, running, and threaded properties set to False.

The `run` method (which, in the example above, is triggered by the
`start` method) checks the active status and calls `open()` if it's
False. Because `start()` was used to wrap the `run` loop in a thread,
the `r.threaded` value began as True, too.

When `stop()` was called, running (and, thus, threading) became False.


**** WRONG ***

    THIS PORTION OF THE DOCUMENT NEEDS CORRECTION IMMEDIATELY!
    ALSO: Look into the Runner code to see why the active state is not
          set to False when the run loop terminates.

The following statement is incorrect!
    
    The active state, however, was not affected. This means that a Runner
    may be stopped and then started again using the same set of files or
    connections (or whatever) that it used in the previous operational
    session.
    
Once stop() is called, the run() loop exits and anything left `open` will
fall out of existence. There's no way to keep connections open at that point.

**** /WRONG **** 



#### Overriding Runner methods

Here's another sample to demonstrate that. In this one, we'll create
a Runner subclass that bumps the value of an integer every 1/10th of
a second.

```python3

from trix.util.runner import *

class CustomIo(Runner):
  def open(self):
    self.i = 0
    Runner.open(self) # Be sure to init the superclass `open` method!
  
  def io(self):
    self.i += 1


rs = CustomIo() # Create the Runner-based `CustomIo` object
rs.start()      # start the object in a thread

rs.i            # wait a bit and see that self.i is increasing se
rs.i            # time passes...
rs.i

rs.shutdown()   # the shutdown() method calls stop() and close().

```



#### Echo client

Here's a simple Runner-based client that interacts with the default
echo server defined in `trix.data.Server`.

```python3

from trix.util.runner import *

class SimpleEchoClient(Runner):
  def __init__(self, url):
    Runner.__init__(self)
    self.url = url
    self.con = None
  
  def open(self):
    self.con = trix.ncreate('net.connect.Connect', self.url)
  
  def close(self):
    self.con = None
  
  def io(self):
    intext = self.con.read()
    if intext:
      self.output(intext)

server = trix.ncreate('net.server.Server', 9999)  # create server
server.start()                                    # start server

client = SimpleEchoClient(9999).starts()          # start client

client.con.write("Hello, World!")                 # send data

```























#### signal handlers

The Runner superclass Output provides potentially useful pause/resume
features for output. If I mess up on any of the examples above, it's
could cause the Ctrl-C (or other key combos) to flake out, preventing
the KeyboardInterrupt (for example) from stopping the run loop.

When this happens, I usually try (and fail) to stop the process using
Ctrl-d, then I just close the terminal window and try to debug the
problem. I sincerely hope this doesn't happen to you, but... knowing 
my track record, it very well might.

I'll make a serious effort to have all such bugs eradicated by the
final draft. However, that's still years away so - until then - please
be patient with me :)











