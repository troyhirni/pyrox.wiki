


# data package

File system features are implemented by the `fs` package.

* [data module](#data)
  * [Cursor](#cursor)
  * [Database](#database-module)





## data

The `data` package contains modules that store, manipulate, and 
analyze data in various formats.



## cursor

Under Construction.



## database

The data.database module defines a Database class that can provide 
[Python Database API Specification v2.0](https://www.python.org/dev/peps/pep-0249/)
access without limiting end users' choice to a specific DBMS.
Software distributors can provide configuration files that allow for a
variety of choices in which database to use.


### database.Database

The Database constructor accepts several argument sets.

The simplest way to create a Database object is by passing the path
(as a keyword argument) to a database file. Unless specified the 
default dbms, sqlite3, will be selected. If the specified path does 
not exist, a new database file will be created.

    # create a database
    from pyrox.data import database
    db = database.Database(path="test.sqlite")



##### __init__(self, config=None, *a, **k)
    Pass a config dict with keys:
     - module: a db-api module or module name (default: "sqlite3")
     - args  : arguments to be passed to the open() method.
     - path  : file path to the db file (if applicable); if included,
               this value is prepended to args.
    Or, pass the file path to the JSON or python text representation
    of a dict containing such a configuration.


##### __del__(self)
    Close this database if open.


##### close(self)
    Close this database (if open).


##### commit(self)
    Commit current transactions.


##### rollback(self)
    Rollback current transactions.
    

##### config(self, config=None, *a, **k)
    Return a config dict based on the common pyro(x) rules.
    

##### create(self)
    Initialize database using "create" category of the sql dict
    defined in config. This category is a list of sql statements
    intended to define tables and indices, and to populate tables
    if needed. Also creates a __corectl table with one field whose
    value is set to the current __corectl version, 3.


##### cursor(self)


##### execute(self, *args)
    Execute a query; all arguments are passed directly to the DB-API-2
    execute() method for the currently open database.


##### open(self, **kwargs)
    Open database using preconfigured arguments and optional kwargs.


##### opq(self, qname, *args)
    Pass query name as defined in config in the 'op' section, and 
    any arguments required by the query; Executes the query and 
    returns a cursor.


##### ops(self, qname, *args)
    Execute a list of queries specified by an op name. This only 
    applies to op values that are lists of queries to execute.
    On error, rollback.


##### qlist(self, queries, cursor=None)
    Execute list of query strings. On error, rollback.


##### qmany(self, sql, *args)
    Just like query, but uses executemany.


##### query(self, sql, *args)
    Execute query with given args; Rollback on error.


##### xdata(self, **k)
    Return a dict containing debug information.


##### cat(self, cat)
    Returns the named SQL query category as a list or a dict (as 
    defined in configuration).
