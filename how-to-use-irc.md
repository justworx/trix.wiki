

# How to use IRC Connectivity

The `trix.net.irc` package provides a collection of classes that 
facilitate connection to and use of IRC servers. 

There have been a few somewhat extreme changes since this document
was last updated. Most important among these changes is that the
Bot class now replaces irc_client as the manager of irc connections.
The irc_client.py module and references to it in irc/__init__.py have
been removed.



###### Still Under Construction!

    *This package and it's documentation will likely change!*
    
    The `trix.net.irc` package is under construction and will almost
    certainly undergo sweeping changes. Do not count on much of it
    to remain the same from one push to the next.
    
    The documentation here expresses only how things are now. It's
    very likely that much of it will continue to change until I've
    found an elegant way to make irc work.



###### Current Limitations

The Bot class still has absolutely no CAP connection abilities. I'm
reading up on that as time permits, and hope to add the ability to
connect to servers that require CAP soon. However, SSL should be 
implemented automatically by the `sockcon` base of the irc_connect
classes (though I haven't tested this yet).





## Using Bot

The easiset way to create an irc bot connection is to create
a Bot object and call its `start()` method.

On the Bot object's first init, a series of configuration input
prompts will collect the information necessary to create a conenction
to an IRC server - that is, server, port, nick, etc... This config
data is stored in a file at ~/.config/trix/irc/bots/<bot_name>.conf


```python3
from trix.net.irc.bot import *
b = Bot("BOT_NAME")  # <-- series of connect prompts on first run
b.start()

```

At this point, if you've entered your setup configuration correctly,
your bot should be attempting a connection to an irc server. 



#### Editing Configuration

Configuration is accessible through the `Bot.config` property, which
returns a dict. Although the config dict's properties are ignored
during runtime, they may be altered and saved so as to be used in
subsequent connection sessions.

Changes to the `Bot.config` property dict may be saved using the
`Bot.jquery.save()` method.


```python3
from trix.net.irc.bot import *
b = Bot("BOT_NAME")
b.config['connections']['<CON-ID>']['realname'] = "My new name!"
b.jconfig.save()

# next time running, the new 'realname' value will appear.
b.start()

```

The future may hold more convenient configuration interface. For now,
finding and editing the config file might be the best option. (They
are stored in the ~/.config/trix/irc/bots directory.)




#### Running on Multiple Servers

If you want your bot to connect to multiple servers, call the
`addconfig()` method once (or more!) for each server; you'll be 
prompted for the same set of config questions as on first init.


```python3
from trix.net.irc.bot import *
b = Bot("BOT_NAME")
b.addconfig()
b.start()

```


#### Multiple Bots

The Bot class is designed to contain all your trix IRC connections
in one object.

While it's possible to have more than one Bot object running at the
same time, it may end up being neither necessary nor practical. 
Though efforts will be made to allow the use of multiple bots, some 
features may not work correctly with multiple bots opperating in the 
same trix instance.

Time will tell.




## How Bot Works

The `Bot` class is based on `net.client.Client`. It contains a set
of irc connections and a few methods for management of those 
connections and their configuration.

Bot overrides these `Client` methods:
  * handleio - Parse and handle input text
  * handlex  - Display exception information


Bot contains one or more `irc_connect` objects, which are based on
`Connect` (which, currently, is just `sockcon` with a different 
name).

The `irc_connect` class represents one irc connection. You can 
obtain a list of open irc_connect objects by calling your `Bot`
objects' `conlist` property.

```python3
from trix.net.irc.bot import *
b = Bot("botix")
b.start()

b.conlist

```

Obtain a pointer to any available irc_connect object from the
Bot object's `Bot.connections` property.

```python3
from trix.net.irc.bot import *
b = Bot("botix")
b.connections    # {} empty dict

b.start()

b.connections    # dict containing connectionid/irc_connect objects

```


#### Plugins

Each irc_connect class is responsible for its connection maintenance, 
but also holds and manages a set of plugins that provide the features
of your bot. 

Each irc_connect configuration contains its own unique set of plugin
configurations (which are used to create its own distinct set of
plugin objects) so that behavior of each connection can be unique.
Each irc_connect object may disable or enable plugins as desired
without affecting the operation of other connections. (To disable
plugins at startup, add "active=False" to the individual plugin's
config dict.)


###### Available Plugins

Available plugins at the time of this writing include:
	* calc     - calculate math expressions, temp conversions
	* plugin   - load, unload, or reload a plugin during runtime
	* info     - get various information collected during operation
	* dict     - dictionary lookup ("dict word")
	* command  - JOIN, PART, etc...
	* action   - actions to perform on various irc events (join, etc..)
	* rawlog   - writes exactly what was received to a log file
	* announce - lookup/display titles of web pages posted in channels

*BE AWARE THAT THESE PLUGINS ARE IN VERY EARLY DEVELOPMENT - A LOT 
MAY CHANGE BEFORE THERE'S ANY KIND OF STABILITY IN HOW PLUGINS ARE
USED, CALLED, MANAGED, ETC...*



...more to come...









