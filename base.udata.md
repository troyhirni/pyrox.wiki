Provides access to additional data from the [Unicode Character Database](http://www.unicode.org/ucd/).

Currently, the only use for it is to detect whether a given character has a given property. There's a lot left to do, but I hope to provide a great deal more information than is available from python's unicodedata module.

##Example##

    import time
    from pyrox.base import fmt, udata
    
    def propinfo(c):
        r = [["PROPERTY","EXISTS","TIME-ELAPSED"]]
        for p in udata.propnames():
            time.sleep(0.01)
            t = time.time()
            r.append([p, udata.hasproperty(c, p), time.time()-t])
        
        return r
        
    
    # format the results in a grid
    g = fmt.Grid(sep="   ")
    
    # get/display info for a space character
    print("\n")
    g.output( propinfo(u'!') )


Clearly, there are some hasproperty() checks that take longer than others, and they should be avoided when time is an issue and the number of characters being tested is large.

