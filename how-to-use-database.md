
# How to use `Database`

The Database class is a wrapper for DB-API 2.0 database access. Pass 
the `Database` constructor a config dict and/or kwargs with keys:

Pass a config dict and/or kwargs with keys:
 * module: a db-api-2 module or module name (default: "sqlite3")
 * args  : arguments to be passed to the open() method.
 * path  : file path to the db file (if applicable); if included,
           this value is prepended to args.
 * auto  : Bool; auto-init blank database if True.
 * sql   : If auto is True, a config key "sql" must also exist 
           with a dict value containing a "create" key with a 
           list of sql statements that define the structure of
           the database. This dict may also contain an "op" key
           with a dict containing named sql queries that will be
           triggered by the `Database.opq` and `Database.ops`
           methods.

Alternately, `config` may be given as a file-based database's path 
with optional kwargs specifying the other params.

```python3
from trix.data.database import *

db = Database("simple.db") # create and open a database
db.open()

db.execute("create table Simple (aword)") # create the db structure
db.execute("insert into Simple values (?)", ['Hi!']) # add a record

db.execute("select * from Simple").fetchall()

# clean up
db.close()

```


#### Why use `Database`?

Clearly, the use of the `Database` object is similar to that of the
DB-API-2 object it wraps. There's an `execute` method, `commit` and
`rollback`, `open` and `close`, and several other features that match
the names of DB-API-2 objects and are used in roughly the same way.

The real purpose for this wrapper is in configuration for application
use. The `Database` class, when shipped with a correct set of config
file, can allow for user-selection of the various database management 
system such as sqlite3, mysql, etc...

The benefit is in the "auto" and "sql" config params. The example
below may serve to give a rough idea of how this works.

```python3
from trix.data.database import *

# create and open a database object with initialization queries
db = Database("test.db", auto=True, sql=dict(
      create=["create table test(a,b,c)"],
      op={'add':"insert into test values(?,?,?)"}
    )
  )
db.open()

# add some records
db.con.execute('insert into test values(1,2,3)') # the old way
db.opq('add', [4,5,6])                           # the new way
db.opq('add', [7,8,9])

# select the records
c = db.execute('select * from test')
c.fetchone()
c.fetchall()

# clean up
db.close()

```


#### Database Config

The "sql" keyword argument's dict is split into two parts:
 1. "create", for automatically creating a database on the first use
 2. "op", to store preconfigured queries for use by an application

The "create" and "op" features offer the benefit of removing query
definitions from code. When placed in configuration files, a selection 
of database management systems can be offered - one config file for
each available DBMS. End users can then select from a list of choices
most suitable to their environment.

Having "op" queries predefined means the various queries can also be
tailored to the selected DBMS. Queries that work in one DBMS may fail
in another; such customization may be important in many cases.

The "auto" param makes sure the database exists while initializing. If
`auto` is True and the specified database does not exist, then it will
be created on the first call to open, using the specified "create"
list of queries.




