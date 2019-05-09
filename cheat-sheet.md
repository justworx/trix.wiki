

# cheat sheet

Here are some naming and usage conventions that make it easier to 
remember how to use trix. 


#### common class methods

The following is a list of methods that are available in many class
instances:

* status  - return a dict containing relevant status information
* display - print the status in JSON display format.


Not sure how to handle `start()` since there's a trix.start and a 
Runner.start. I guess just to say that trix.start() will accept any
callable object and will execute it once in a thread, while Runner
will repeatedly call its io() method until Runner.stop() is called.


#### Runner: start / active / running

Classes based on the Runner class (referred to here as "active" 
classes) also implement a `Runner.start()` which repeatedly calls the 
`Runner.io()` method in a thread until `Runner.stop()` is called. When
an object of an active class is active, it has been opened using the
`open` method. When `close` method is called, the object becomes 
inactive. That is, the object's `active` property is False but the
class is still referred to as an active class.

Even when an object is active, it may not be "running". Only when the
`running` property is set to True is the object is said to be running.
The running state typically relies on the object being active, and 
a Runner object will automatically call `open()` if the `active`
property is not already set to True.

Runner objects become active and running in a thread when their `start`
method is called. Calling `stop` will remove the running status and 
end the threaded operation (that is, will stop the repeated calling of
the `Runner.io` method.

    NOTE: This should not be confused with the `trix.start()` method,
    which accepts a callable object as its argument and executes it 
    in a new thread. Although the callable does perform its task in 
    a thread, callables executing in a `trix.start()` thread aren't 
    given an active designation of True or False - they're active 
    at all times until their processing is discontinued, so they are
    not referred to (in this documentation) as active classes.

__RECAP:__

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

[How to use Runner](/how-to-use-runner.md)



###### starts

Start the object in a thread and return the object. This method is
available to all classes based on util.Runner.


###### shutdown

Any object associated with a socket should have a shutdown method
that stops running "active" objects and closes the connection, or
simply closes the connection for "passive" objects.



#### propx

The propx set of classes include both properties and methods, each of 
which may return an normal object or another propx object. In cases 
where another propx object is returned, dot-notation may be used to 
call methods of that object. In cases where the return value must be 
an object that is not a propx object, but simply a scalar, list, dict, 
or a more complex object (such as a Scanner, Cursor, etc...), or even 
None (such as with display methods), the method is referred to as 
"terminal". That is, no further "chaining" of one method to the next 
may be used. Receiving the final result ends the possibility of
further propx calls.

```python3
import trix
trix.npath().list     # returns a proplist object, so is not terminal
trix.npath().list.o   # returns the actual list object. (terminal)
trix.npath().list()   # returns the actual list object. (terminal)

```

[How to use propx](https://github.com/justworx/trix/wiki/how-to-use-propx)



#### fs

The file system classes contain many common method names. Besides the
shared features of the Path class (the root of `fs` class hierarchy),
the function and naming of all file-access classes (File, Gzip, etc...)
are named the same.

 * read - reads file content
 * write - writes file content
 * reader - returns a stream `Reader` object
 * writer - returns a stream `Writer` object

Further, the move, rename, copy, etc... are common among all file and
archive classes.

[trix.fs](https://github.com/justworx/trix/wiki/trix.fs#trixfs)

