The base.fmt module defines classes that are preset to provide text in a specific format. The idea is to create and store a formatting object, then pass data to it for translation to text or for display.

### Examples

    from pyrox.base import fmt
    
    # json formatting
    j = fmt.JSON()
    
    # return data in text format
    t1 = j([1,2,3,'Go!'])
    print (t1)
    
    # use output() to display formatted result
    catlist = ["felix", "the", "cat", "list"]
    j.output(catlist)
    
    
    # json display formatting
    jf = fmt.JFormat()
    pretty = jf({"favoriteCatList" : catlist})
    print (pretty)
    
    # grid example
    g = fmt.Grid(sep='    ')
    g.output( [[1,2,3,9999999], ["one","two","three","NINES!"]] )
    

    # table example
    x = [1,2,3,4,5,6,7,8,9.10.11.12]
    fmt.Table(width=3).output(x)
    fmt.Table(width=4).output(x)

    # -- done ---
    

