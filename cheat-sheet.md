

# cheat sheet

Here are some naming and usage conventions that make it easier to 
remember how to use trix. 


#### methods

The following is a list of methods that are available in many class
instances:

* status  - return a dict containing relevant status information
* display - print the status in JSON display format.


Not sure how to handle `start()` since there's a trix.start and a 
Runner.start. I guess just to say that trix.start() will accept any
callable object and will execute it once in a thread, while Runner
will repeatedly call its io() method until Runner.stop() is called.


###### start / active

Objects based on the Runner class (referred to here as "active" 
objects) also implement a `Runner.start()` which repeatedly calls the 
`Runner.io()` method in a thread until `Runner.stop()` is called.

    NOTE: This is not to be confused with the `trix.start()` method,
    which accepts a callable object as its argument and executes it 
    in a new thread. Although the callable does perform its task in 
    a thread, callables executing in a `trix.start()` thread aren't 
    given the designation "active".


###### starts

Start the object in a thread and return the object. This method is
available to all classes based on util.Runner.


###### active vs. passive objects

Classes based on Runner are considered "active", while others should
be though of as "passive".

Examples include:

* Server is always active   - based on Runner (and sockserv).
* Client is always active   - based on Runner.
* Connect is always passive - based on sockcon.
* Handler is always passive - based on sockwrap.

These designations don't necessarily apply to callable objects 
threaded via `trix.start()`, which is typically intended to handle
some long-running calculations without causing delays in the main
thread.


###### shutdown

Any object associated with a socket should have a shutdown method
that stops running "active" objects and closes the connection, or
simply closes the connection for "passive" objects.


