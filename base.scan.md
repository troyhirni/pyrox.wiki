The base.scan module's ScanText is under construction. 

Much of the foundation work is done, but it's still lacking most of the functionality that will make it useful. More information will be added here as additional functionality becomes available.

Pass a byte or unicode string to the scan.scan() method, and a scanner object of the appropriate type is returned. Use it to move through the given data.

**Example**

    from pyrox.base import scan
    s = scan.scan(u'1-1 was a race horse; 2-2 was one, too!')
    s.cur
    s.cat
    s.next()
    s.move(2)
    s.passwhite()
    s.rest
    s.seek(';')
    s.rest
    

