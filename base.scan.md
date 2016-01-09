The base.scan module's ScanText is under construction. 

Much of the foundation work is done, but it's still lacking most of the functionality that will make it useful. More information will be added here as additional functionality becomes available.

Pass a byte or unicode string to the scan.scan() method, and a scanner object of the appropriate type is returned. Use it to move through the given data.

**Example**

    from pyrox.base import scan
    
    # get a scanner for a unicode string
    s = scan.scan(u'1-1 was a race horse; 2-2 was one, too!')
    
    s.cur         # return the current character
    s.cat         # return the current character's unicode category 
    s.next()      # return the current character and move forward by one
    s.move(2)     # move forward by two characters
    s.passwhite() # move forward to the next non-white character
    s.rest        # return text from the current position
    s.seek(';')   # move forward to the next occurrence of ';'
    s.rest
    
    #

