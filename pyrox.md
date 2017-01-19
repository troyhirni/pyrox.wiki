# The pyrox module

The pyrox module defines classes and functions that represent the 
barest necessities - features likely to be needed by nearly all 
project subpackages and modules.


### Imported definitions

To satisfy the goal of unicode support in both major versions of
python, basestring and unicode are defined as str when running in
python 3. All coding within the project specifies unichr, unicode,
or basestring as appropriate (even though in 3 they're all equal to 
str).

    
    try:
      basestring
    except:
      basestring = unicode = str
      unichr = chr
    


Global variables that may need to change across the package are also
set here:


    DEF_INDENT = 2
    DEF_ENCODE = 'utf_8'


An `AUTO_DEBUG` global is also set to True for development, and False 
for release versions. When set to True, the dev module's debug()
function is called so that extensive exception information is always
displayed.

    
    AUTO_DEBUG = True
    


### Classes

To keep memory-use low, nothing is defined or imported into the 
project's package __init__ module except the features necessary to
the factory-creation scheme (or for debugging in development versions
of the package).

The project's package __init__ module defines a `Base` class with 
several very important classmethods used nearly everywhere in the 
package.





#### Base

The `Base` class defines classmethods that support the use of factory
objects to create whatever is needed - but only _when_ it's needed.



##### `Base.config(*a, **k)`

The `config()` classmethod returns an object that handles reading and
writing of config files in the default package format, json. Pass
a file path and file-related arguments and kwargs to the config 
classmethod, then call `read()` or `write()` on the returned object
to read or write configuration objects.

When writing, the `config()` classmethod always converts any object
(even strings) to the json format for storage in the file. That means
only json-compatible objects (strings, lists, dicts, etc...) can be
stored in a config file.

    
    # configuration data can be any json-supported object
    configData = dict(configitem1='foo!', item2=[1,2,3])
    
    # get a Config object from any file path
    configFile = Base.config('~/some/config.conf')
    configFile.write(configData)
    
    # now read it back from the file
    print (Base.config('~/some/config.conf').read())
    


##### `Base.create(cls, conf, *a, **k)`

The `create()` classmethod creates an object of most any kind based
on the value of the `conf` argument, and possibly additional args and
kwargs. The `conf` argument type may be dict or string.

When `conf` is a dict, it must contain a `type` key that contains a
string value specifying the dot-separated "pythonic" path, starting
with (optionally) any package(s) leading to an (again, optional)
module where the (required) class name is defined.

Nearly any object in scope may be created using the `Base.create()` 
method, including python built-in objects.

When `conf` is a string, the value specifying the dot-separated 
"pythonic" path, starting with (optionally) any package(s) leading
to an (again, optional) module where the (required) class name is 
defined.

    
    # a simple one; no arguments except the type spec
    print (Base.create('list'))
    

When arguments are required or desired, they can be appended after
the type specification string.

    
    # passing arguments to the constructor
    myio = Base.create('io.FileIO', 'some/existing/file.txt')
    

When `conf` is a dict, it must contain a `type` key that contains a
string value specifying the dot-separated "pythonic" path, exactly as
if `conf` were a string. Arguments my also be specified in an `args`
key with a list value. A `kwargs` key may also be used to specify 
keyword arguments to pass to the constructor when the object is
created.

    
    # list example, above, using a dict instead of a string
    conf = {'type' : 'list'}
    li = Base.create(conf)
    
    # io.FileIO using a dict specification
    myio = Base.create({
      'type' : 'io.FileIO',
      'args' : ['some/existing/file.txt'],
      'kwargs' : {'mode' : 'a'}
    })
    

Note that arguments given to the create method replace arguments as
specified by a dict-type specification's `args` key. Values passed by
keyword argument, however, only update the list of arguments given by
the `kwargs` key value.

    
    conf = {
      'type' : 'io.FileIO',
      'args' : ['some/existing/file.txt'],
      'kwargs' : {'mode' : 'a'}
    }
    myio = Base.create(conf, 'other.txt', mode='w', closefd=False)
    
In this example, the io.FileIO constructor ends up being called as 
    
    `io.File('other.txt', mode='w', closefd=False)`
    
The given type remains the same, but:
 * the conf args are overwritten as 'other.txt' by the path given the
   create() method as an argument;
 * the `conf` kwarg `mode` is overwritten by the `mode` kwarg given 
   to the constructor;
 * the default `closefd` value (True) is updated to False by the 
   `closefd` kwarg given to the create method.



##### `def innerpath(cls, innerPath=None)`

The `innerpath()` classmethod expands a pythonic object path from a
path within another package (if any) to the full path required for 
import. This is important in case the project package exists inside
another package or subpackage. Consider this path to the data.pdq
module's Query class:

  
    print (Base.innerpath('data.pdq.Query'))
    

When called from inside the project package, the path is prepended
with a dot-separated list of containing packages and the object can
be created even from deep within a set of containing subpackages.


##### `def ncreate(cls, innerPath, *a, **k):

The `ncreate()` method works just like create, except that the object
path specification must exist within this project package and must be
given as if from within this project. For example, this project 
package contains a `data` subpackage which contains a `pdq` module
that defines a `Query` class, so the class specification string to
that would be 'data.pdq.Query'.

    
    q = Base.ncreate('data.pdq.Query')
    

All classes within this project use `ncreate()` when factory-creating
another class within the project; that way, this project package can
be placed within other packages and subpackages without breaking. 





#### TFactory

The `TFactory` class is responsible for generating types and classes
given arguments as passed to `Base.create`. The `TFactory.type` 
property returns a type.

    
    listfactory = TFactory('list')
    print (listTfactory(["Ready...", "Set...", 'GO!!!'])
    




#### Factory

The `Factory` class, based on `TFactory`, holds arguments and kwargs
for creation of objects as specified (as shon in `Base.create()`, 
above) to its constructor.

    
    listfactory = Factory('list', ["Ready...", "Set...", 'GO!!!'])
    print (listfactory())
    




### Functions



##### debug(debug=True, showtb=True)

Sets a callback hook that formats exceptions in human-readable json.
This projects exceptions are full of an extraordinary amount of info
and it's pretty hard to read when it comes up unformatted in the
python interpreter (such as, when debugging and testing).



##### tracebk()

The tracebk() function is used internally to package traceback info
as a list and place it into the data contained by exception objects
so that this information can be passed on to logs or to self-analysis
algorithms.



##### xdata(xdata=None, **k)

The xdata function is for project modules and classes to use when an
exception is raised; All exceptions generated by this project should
be passing the maximum possible amount of relevant information to 
describe any error.

The optional argument, `xdata`, is a dict containing any information
that might already have been logged (by some other call to `xdata`). 
Keyword arguments always update the `xdata` argument.

The `xdata` function calls `tracebk()` and stores the result in a
`prior` key in cases where a caught Exception is being rethrown.
