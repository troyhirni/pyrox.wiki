##base.fs module

The fs module defines classes for dealing with the file system.

### Examples

    from pyrox.base import fs
    
    # use a directory object; list the directory contents with ls()
    d = fs.Dir()
    d.ls()
    
    # create a file to write/read
    f = d.file('my-sample-utf16.txt')
    if not fname in d.ls():
      f.write(u"Hi, I'm utf16 text!", encoding='utf_16')
    
    # now read your file
    f.read(encoding='utf_16')
    
    # check out the binary version; Notice the BOM at the front
    f.read(mode='rb')


