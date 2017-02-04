

# fs package

File system features are implemented by the `fs` package.

* [fs module](#fs-module) - Basic file-system operations, io
  * [Path](#fspath)
  * [Stream](#fsstream)
  * [Reader](#fsreader)
  * [Writer](#fswriter)
  
* [dir module](#fs-dir-module) - Manipulate/read directories
  * [dir.Dir](#dirdirpath)

* [file module](#fs-file-module) - Basic file io
  * [file.File](#filefilefspath)



## fs module

The `fs` module contains the most basic necessities for finding and
reading directories and files of any kind supported by the package.



### fs.Path

The `fs.Path` class implements features related to file system paths.


##### fs.Path.__init__(path, **k)

Pass a string `path` to the `fs.Path` constructor. The given path is
passed to the `Path.expand()` classmethod along with any keyword
arguments supplied to the constructor.

    p = fs.Path('myfile.txt')

The resulting path must exist or an error will be raised, but the
`Path.expand()` method may be directed (by keyword args) to ignore
this or to extend the path as needed and (optionally) "touch" the 
specified file. See the `Path.expand()` documentation for details.


##### fs.Path.__str__()

Returns the path this object represents as a string.

    p = fs.Path('myfile.txt')
    print ("This is the path to my path: %s" % (p))


##### fs.Path.__unicode__()

Returns the path this object represents as a unicode string. This
method exists so that the following will work in python 2:

    p = fs.Path('myfile.txt')
    print ("The whole world recognizes my path: %s" % (unicode(p)))


##### fs.Path.parent property

Returns the parent path of the path this object represents.

    p = fs.Path('myfile.txt')
    print ("Parent path: %s" % (p.parent))


##### fs.Path.path property

Returns or sets the fully-expanded path this object represents.

    p = fs.Path('myfile.txt')
    p.path = "no/your/file.txt"
    print ("This path: %s" % (p.path))


##### fs.Path.mime property

Return a `fs.mime.Mime` object for this object's path.

    p = fs.Path('myfile.txt')
    p.mime.guess # ('text/plain', None)



#### path methods

All Path object methods include a first argument `path` that allows
specification of a target path to operate on instead of self.path. If
a full path is given, that path is used instead of self.path. If a
partial path is given and this path is a directory, the given `path`
is appended to this path (and if this path is a file, an error is
raised). 


##### touch(self, path=None, times=None) method

Touch file at path. Arg times applies to os.utime().


#### merge(self, path) method

If `path` argument is a full file path, returns `path` value. 
Otherwise, returns the given `path` relative to self.path.

    p = fs.Path('~/test')
    print (p.merge('testfile.txt'))


#### os.path cover methods:

These methods directly cover the `os.path` methods they're named for.


##### exists(self, path=None) method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) exists.


##### isfile(self, path=None) method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) is a file.


##### isdir(self, path=None) method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) is a directory.


##### islink(self, path=None) method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) symbolic link.


##### ismount(self, path=None) method

Returns a boolean indicating whether `self.path` (or the path adjusted 
for the optional `path` argument, if given) is a mount point.







### fs.Stream

The purpose of the `Stream` class is to hold and properly close/clean 
up various kinds of streams and streamlike objects while providing
a common interface for transmitting data that is typically - but not
necessarily - from actual streams; any kind of producer would do,
even if a Stream subclass were needed. (Eg, see the CSVReader, in the
fs.csv module.)
	
Create by passing any object that implements read(), readline(),
write(), writeline(), close(), and the `lines` generator. This can 
be a file stream, streamed buffers, or whatever... as long as it 
implements the basic streaming methods.


#####  fs.Stream(self, stream):

The Stream constructor requires a stream object of any kind (such as
an open file stream, io.StringIO, etc...)


##### detatch(self):

Return a good copy of this stream, nullifying the internal copy.


##### close(self):

Close the stream held by this object. This method is automatically
called when the containing Stream object is deleted.







### fs.Reader

The `Reader` class is the base for classes that wrap a stream (or 
producer of any kind) in an interface for reading data. 

Create an `fs.Reader` by passing a stream object and, optionally, an
encoding keyword argument. If an encoding is specified, it will be
used to decode data read from the stream before being returned by the
various Reader methods. Otherwise, the data will be returned exactly
as read from the stream.

    r = fs.Reader(open('my/file.txt', 'r'))
    r.readline()

NOTES:
 * An important feature of `fs.Reader` is that (unless the stream is
   detatched) the stream will be closed when the object is deleted.
 * Readers can be iterated.


##### encoding property

Returns the encoding as specified to the constructor, or None.

	
	
##### lines(self) method

A generator that return lines from this stream.

    r = fs.Reader(open('my/file.txt', 'r'))
    for line in r.lines:
      print(line)


    
##### readline(self) method:

Read a line decoding as specified by `encoding` passed to the
constructor. 

NOTE: If no encoding was specified, this method is replaced by
      a direct all to self.stream.readline()


   
##### read(self, *a):

Read stream, decoding as specified by `encoding` passed to the
constructor. 
		
NOTE: If no encoding was specified, this method is replaced by
      a direct all to self.stream.read()






### fs.Writer

The `fs.Writer` class is the base for classes that wrap a stream (or 
producer of any kind) in an interface for writing data. 

Create a writer by passing the constructor a writable stream (or any 
object that implements `write` and `writelines` as io streams does).

    w = fs.Writer(open('myfile.txt', 'w'))
    w.write("Hello, world!")



##### write(self, data):

Covers the typical stream write method.


##### writelines(self, datalist):

Covers the typical stream writelines method.




## fs.dir module

The `fs.dir` module defines a `Dir` class that's useful for working 
with directories and the files they contain. It's especially useful
when used from the python interpreter.


### dir.Dir([Path](#fspath))

The `dir.Dir` class implements features related to file system 
directories. Some features are intended to be useful in scripts and 
applications while others are better-used in the python interpreter.

    d = dir.Dir('.')
    print (d.ls())

The `Dir` class is based on `fs.Path`, so all Path methods are 
availiable.
    


##### Dir.__init__(path, **k)

The `dir.Dir` class constructor arguments are exactly the same as for 
`fs.Path` except that the path given must specify a directory.



#####	__getitem__(self, key):

The __getitem__ method allows easy access to the items in the
`fs.Dir` objects current directory.

    # print the first item in the 'my/path' directory
    d = fs.Dir('my/path')
    print (d[0])
	
	

##### cd(self, path):

Change the directory this `fs.Dir` object is pointing to. The `path`
argument must specify a file or the link to a file. If given as a
partial path, `path` is sought within this object's directory.

    d = dir.Dir()
    print (d.path)
	
	
##### ls(self, path=None):

List directory at path, or within this object's directory if no path
is specified.



##### head(self, path, lines=12, **k):

Return the first `lines` lines in the file `path`.

    d = dir.Dir()
    print (d.head('test.txt'))
    print (d.head('test.gz'))
    print (d.head('test.txt.tar.gz', member='test.txt')


##### read(self, path, **k):

Return contents of file at `path`.



##### file(self, path, **k):

Return a file wrapper object (e.g. `fs.File`, `fs.zip.File`, etc...)
to the given path.



##### mkdir(self, path, *a):

Create a directory described by path. If appended, additional 
argument (mode) is passed on to os.makedirs().



##### mv(self, pattern, dst):

Move pattern matches to dst.



##### rm(self, pattern):

Remove files matching pattern.



##### match(self, pattern):

Return matching items (within this directory) for the given pattern. 

	
	
##### search(self, path, pattern=None, **k):

Search directories recursively starting at the given `path`; Return 
list of all paths unless argument `pattern` is specified.

KEYWORD ARGUMENT:
* If `fn` keyword is specified, its value must be callable; this 
 callable will be called once for each result path. If args 
 keyword exists, it must be an array of values to be passed as 
 individual additional arguments to fn.

    WARNING: There is no 'confirm' or 'undo' when passing a 'fn'.     
             ALWAYS CHECK the find results *without a function* 
             BEFORE using it with a function.



##### find(self, pattern, **k):

Calls the .search() method passing this object's path and the 
given `pattern` and keyword args. Read the search method help for
more information.




## fs.file module

The file module defines the `file.File` class, the base for other
specialized classes within the fs package. A `File` object represents
one file on disk. It provides open, read, write, and other features.


### file.File(fs.[Path](#fspath))

The `File` class implements reading and writing of files. It's the 
base for a set of subclasses that share a common interface for file
operations. File is based on fs.[Path](#fspath), so all Path methods
and properties are available in a File object.


##### reader(self, **k):

Returns a basic stream `Reader` instance, defined in the fs.path
module. This `reader` method can be inherrited and used by any 
file type wrapper whose open method produces a file-like object.
Subclasses need only implement an open() method that returns a
stream with `read`, `readline` methods, a line generator property,
and support for iteration.

All arguments are passed by keyword. Pass either:
 * stream - a stream object that implements read(), readline()  
            and the line generator;
 * mode   - override the default mode, "r"

Additional keywords are passed to the open method of an object 
returned by the `File.opener` property. Such an opener will work
from the earliest versions of python using the file() constructor,
through the later versions using `open()` and `codecs.open()`, up
to the most recent versions, which use the `io.open()` method.

As far as kwargs go, defaults will always work (and usually best)
for calls from project methods, so ftw it's usually just:
    r = File("path.txt").reader()
    r.read()

Note, however, that some specialty classes (eg, from the `csv` 
and `tfile` modules) implement specialty readers that return 
python data objects (list, dict, etc...) so those will often need
to be handled differently. See the help for each `Reader`.

    stream = Base.kpop(k, 'stream')
    if stream:
      return Reader(stream)
    else:
      k.setdefault('mode', 'r')
      return Reader(self.open(**k))



##### writer(self, **k):

Just like `reader` except that its default `mode` keyword value 
is "w" instead of "r", so it writes instead of reads.

r = File('infile.txt').reader()
w = File('outfile.txt').writer()
w.write(r.read())



##### open(self, mode='r', **k):

Open file at self.path. 

IMPORTANT:
 * Returns an open file pointer; Close it when you're done. 
 * To read binary data: theFile.read(mode="rb")
 * To read unicode text: theFile.read(encoding="<encoding>")
 * To write binary data: theFile.write(theBytes, mode="wb")
 * To write unicode text: theFile.write(s, encoding="<encoding>")

With mode "r" or "w", codecs automatically read/write the BOM
where appropriate (assuming you specify the right encoding). 
However, if you have text to save as encoded bytes, you can 
do the following so as to save BOM and bytes as encoded:

    theFile.write(theBytes, mode="wb")

This insures that a byte string (already encoded) is written 
"as-is", including the BOM if any, and can be read by:

    s = theFile.read(encoding="<encoding>")


##### read(self, mode='r', **k):

Open and read file at self.path. Default mode is 'r'.


##### write(self, data, mode='w', **k):

Open and write data to file at self.path.


##### head(self, lines=12, **k):

Top lines of file. Any kwargs apply to codecs.open().



