## pyrox base package

The fmt module defines classes that are preset to provide text in a specific format. The idea is to create and store a formatting object, then pass data to it for consistent display.

### Examples

    from pyrox.base import fmt
    
    # test json formatting
    j = fmt.JSON()
    
    # return data in text format
    t1 = j([1,2,3,'Go!'])
    print (t1)

