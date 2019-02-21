

# trix.net

The `trix.net` package provides a collection of networking classes,
including server and connection classes as well as a `url` module for 
making requests of internet servers.

Most classes have been successfully tested only with TCP connections, 
but should be able to make use of all AF_, SOCK_, and PROTO_ values.
The exception is the `net.url` module, which basically just wraps your
`urllib2` or `urllib.request` module (as suits your python version).


## trix.net.connect

The `connect.Connect` class wraps generic socket connection features.
Pass url parameters when creating a `Connect` object. A connection is
made immediately; failed connections result in an immediate error.

```python3
from trix.net.connect import *
c = Connect("https://example.com/")
c.write("GET / HTTP/1.0\r\n\r\n")
c.read()

```


## trix.net.server

The `server.Server` class is a default, generic server. What and how
it serves content depends on the type of "handler" class given as a 
constructor parameter.

By default, `Server` uses `handler.Handler`, which is a simple echo
server. Obviously this isn't of much use, but it's a good place to
start. Once the concepts are understood, it's fairly easy to create
a variety of Handlers that will work with the generic `Server`.

```python3
from trix.net import server, connect
s = server.Server(9999)
s.start() # start the server in a thread

c = connect.Connect(9999)
c.write("Hello!")
c.read()

```


## trix.net.handler

In addition to the default "echo" handler, the `net.handler` package
provides a few useful handlers, some of which provide support for 
other `trix` package features.


#### HTTP Handlers

The `net.handler.hhttp` module defines a `HandleHttp` class with a
very basic HTTP handler features. It's nothing more than a demo at
this point, and likely will be improved in the near future. It does,
at least, point out the basic structure for an HTTP handler that the
`net.server.Server` class can use.


```python3
from trix.net import server
from trix.net.handler import hhttp
s = server.Server("http://localhost:8888", handler=hhttp.HandleHttp)
s.start() # start the server in a thread

import webbrowser
webbrowser.open("http://localhost:8888")

```



# trix.net.url

Use the `url.open` method to load a webpage.

```python3
from trix.net import url
u = url.open("https://example.com/")
u.charset
r = u.reader(mode='r')
r.readline()

#
# Note:
#  - Content is stored in a `Buffer` object, so all `Reader` methods
#    are available.
#
r.seek(0)
r.readline()

```
