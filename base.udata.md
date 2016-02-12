Provides access to additional data from the [Unicode Character Database](http://www.unicode.org/ucd/).

Function `hasproperty(chr, propname)` detects whether a given character has a given property.

##Example##

    import time
    from pyrox.base import fmt, udata
    
    def propinfo(c):
        r = [["PROPERTY","EXISTS","TIME-ELAPSED"]]
        for p in udata.PropList.keylist():
            t = time.time()
            r.append([p, udata.udata.PropList(p).match(c), time.time()-t])
        return r
        
    
    # format the results in a grid
    g = fmt.Grid(sep="   ")
    
    # get/display info for a space character
    print("\n")
    g.output( propinfo(u'!') )


