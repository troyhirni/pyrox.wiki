

# `fs` package

File system features are implemented by the `fs` package.

* [fspath](#fspath)




### `fs.Path`

The `fs.Path` class implements features related to file system paths.


##### `fs.Path.__init__(path, **k)`

Pass a string `path` to the `fs.Path` constructor. The given path is
passed to the `Path.expand()` classmethod along with any keyword
arguments supplied to the constructor.

    p = fs.Path('myfile.txt')

The resulting path must exist or an error will be raised, but the
`Path.expand()` method may be directed (by keyword args) to ignore
this or to extend the path as needed and (optionally) "touch" the 
specified file. See the `Path.expand()` documentation for details.


##### `fs.Path.__str__()`

Returns the path this object represents as a string.

    p = fs.Path('myfile.txt')
    print ("This is the path to my path: %s" % (p))


##### `fs.Path.__unicode__()`

Returns the path this object represents as a unicode string. This
method exists so that the following will work in python 2:

    p = fs.Path('myfile.txt')
    print ("The whole world recognizes my path: %s" % (unicode(p)))


##### `fs.Path.parent` property

Returns the parent path of the path this object represents.

    p = fs.Path('myfile.txt')
    print ("Parent path: %s" % (p.parent))


##### `fs.Path.path` property

Returns or sets the fully-expanded path this object represents.

    p = fs.Path('myfile.txt')
    p.path = "no/your/file.txt"
    print ("This path: %s" % (p.path))


##### `fs.Path.mime` property

Return a `fs.mime.Mime` object for this object's path.

    p = fs.Path('myfile.txt')
    p.mime.guess # ('text/plain', None)




#### `path` methods

All Path object methods include a first argument `path` that allows
specification of a target path to operate on instead of self.path. If
a full path is given, that path is used instead of self.path. If a
partial path is given and this path is a directory, the given `path`
is appended to this path (and if this path is a file, an error is
raised). 


##### `touch(self, path=None, times=None)` method

Touch file at path. Arg times applies to os.utime().


#### `merge(self, path)` method

If `path` argument is a full file path, returns `path` value. 
Otherwise, returns the given `path` relative to self.path.




#### `os.path` cover methods:

These methods directly cover the `os.path` methods they're named for.


##### `exists(self, path=None)` method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) exists.


##### `isfile(self, path=None)` method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) is a file.


##### `isdir(self, path=None)` method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) is a directory.


##### `islink(self, path=None)` method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) symbolic link.


##### `ismount(self, path=None)` method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) is a mount point.


