
The base.fs module defines classes for dealing with the file system.

### Examples

    from pyrox.base import fs
    
    # use a directory object; list the directory contents with ls()
    d = fs.Dir()
    d.ls()
    
    # create a file to write/read
    f = d.file('my-sample-utf16.txt')
    if not f.exists():
      f.write(u"Hi, I'm utf16 text!", encoding='utf_16')
    
    # now read your file
    f.read(encoding='utf_16')
    
    # check out the binary version; Notice the BOM at the front
    f.read(mode='rb')


### A Gzip example
    
    from pyrox.base import fs
    gz = fs.Gzip('test.gz')
    gz.write('hello, world!')
    gz.read()
    
