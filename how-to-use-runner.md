
# How to use `Runner`

The `trix.util.Runner` class provides methods for managing operations
that repeat a certain task or set of tasks. It makes threading easy
and includes a rich set of convenient management and informational
properties and methods.

The `Runner` class may be run as-is, but it will perform no task that
way. The use of `Runner` consists in overriding it's `io` method (and
potentially other methods, depending on the requirements of the task
to be performed).

Here's a simple (and silly) example of the use of `Runner`.

```python3

from trix.util.runner import *

class HelloForever(Runner):
  def io(self):
    self.output("Hello!")

hf = HelloForever(sleep=1)
hf.start()

self.output ("Ctrl-d to exit")

```


#### How NOT to use `Runner`

The `Runner` class isn't really intended to be used, as shown above,
in the interpreter. Rather, it's intended to be used as part of a
multitasking application that can be controlled in one of several
ways.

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

To create a meaningful runner, the `io()` absoultely must be replaced
to fulfill the runner's purpose. If any files, connections, or other
necessities are required, override the `open()` method, which will be
called as necessary, and `close()` method to handle any cleanup that
may be required after the run loop stops.


To provide clarity regarding this document's examples, the following
methods should also be described here:

  * start    - starts the `run()` method in a thread
  * active   - (property) returns True after `open()` has been called,
               or False after `close()` has been called.
  * running  - (property) returns True after `run()` (or `start()`) 
               has been called.
  * threaded - (property) returns True if the `run()` loop was started
               in a thread.
  * output   - alwasy use the `output()` method when your Runner needs
               to print results directly to the terminal or python
               interpreter.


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

```

In the example above you can see that a newly created `Runner` object
starts with the active, running, and threaded properties set to False.

The `run` method (which, in the example above, is triggered by the
`start` method) checks the active status and calls `open()` if it's
False. Because `start()` was used to wrap the `run` loop in a thread,
the `r.threaded` value began as True, too.

When `stop()` was called, running (and, thus, threading) became False.
The `close()` method is also called, so `active` also becomes False.



#### Overriding Runner methods

Here's a sammple to demonstrate a very simple use of the `open` method
and how it is overridden to prepare for operation. In this one, we
create a Runner subclass that bumps the value of an integer every 
1/10th of a second.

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

Here, the `open()` method prepares for the activity at hand simply by
declaring an object member variable to hold the integer that is to be
updated and displayed every pass through the `io()` method.



#### Echo client

Here's a simple Runner-based client that interacts with the default
echo server defined in `trix.data.Server`.

```python3

from trix.util.runner import *

class SimpleEchoClient(Runner):
  def __init__(self, url, **k):
    Runner.__init__(self, **k)
    k.setdefault('encoding', DEF_ENCODE)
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

server = trix.ncreate('net.server.Server', 9999)     # create server
server.start()                                       # start server

e = 'utf_8'
client = SimpleEchoClient(9999, encoding=e).starts() # start client

client.con.write("Hello, World!")                    # send data

```

If all is well, "Hello, World!" should be echoed by the server and
printed to the terminal.



#### Using `output`, `pause`, and `resume`

Notice in the `SimpleEchoClient` example, above, the use of the 
`output()` method to print text to the terminal. It's important to
develop the habit of using `output()` to display text to the terminal
because the `Runner` class (being based on `trix.util.Output`) may
be "paused", which causes text to be buffered until the `resume` 
method is called.

Runner's pause/resume capability allows switching between the output
from multiple runner-based classes.

```python3

import random
from trix.util.runner import *

class TimePrinter(Runner):
	def io(self):
		self.output(str(time.time()))

class RandPrinter(Runner):
	def io(self):
		self.output(str(random.randint(0,999999)))

tp = TimePrinter(sleep=1)
rp = RandPrinter(sleep=2)

tp.start()
rp.start()

time.sleep(5) # let the above go on a short while...
tp.pause()    # ...then pause printing of times

time.sleep(5) # let rp do it's thing...
rp.pause()    # then hold them both back a bit...

time.sleep(5) #  now let them both run a bit...

tp.resume()   # get final data from tp
rp.resume()   # get final data from rp

time.sleep(1) # give them both a second to output their 
              # final data...
              
tp.shutdown() # ...then shutdown both 
rp.shutdown() 

```

This example is a bit muddled and may be difficult to understand, but
forge ahead. The next section's example will make the use of pause and
resume more clear.



#### global pause

The Runner superclass `Output` provides potentially useful pause and
resume features, but calling `pause()` and `resume()` directly is not
really a useful feature on its own. The use of `pause` and `resume`
will, in practice, typically be all about switching between the output
of Runner-controlled threads on demand. That means, viewing the output
of one runner at a time, which means no more than one runner with
active output at any given time. 

The `Runner` superclass, `Output`, provides a set of global pause
control classmethods which can alter the pause state for all `Runner` 
objects simultaneously.


```python3

import random
from trix.util.runner import *

class TimePrinter(Runner):
	def io(self):
		self.output(str(time.time()))

class RandPrinter(Runner):
	def io(self):
		self.output(str(random.randint(0,999999)))

tp = TimePrinter(sleep=1)
rp = RandPrinter(sleep=2)

Output.pause()

tp.start()
rp.start()
time.sleep(9)

print("TimePrinter:")
tp.flushbuffer()

print("RandPrinter:")
rp.flushbuffer()      # print everything that's been buffered so far


time.sleep(5)         # build up some new buffer data
tp.buffer.read()      # read what's been written

time.sleep(3)
rp.buffer.read()


time.sleep(5)
tp.drain()     # read and return all time data as text
rp.drain()     # read and return all randoms as text

tp.shutdown()
rp.shutdown()

```




#### signal handlers






