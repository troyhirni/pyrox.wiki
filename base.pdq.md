A useful utility for importing text, splitting it into arrays, and manipulating the data as needed.


Here's how to import the bidi-brackets data from the unicode database text file.

**Example 1**
    
    from pyrox.base import fs, pdq, url
    import re

    # import and massage data
    u = "ftp://www.unicode.org/Public/UCD/latest/ucd/BidiBrackets.txt"
    q = pdq.Query(url.open(u).content)
    q.splitlines()
    q.delete(where=lambda r: not r.v.strip())    # delete blank lines
    q.delete(where=lambda r: r[0] == '#')        # delete comment lines
    q.update(lambda r: re.split('(; | #)', r.v)) # split lines
    
    # select from q only the needed columns
    o = q.select(lambda r: r.ii(0,2,4))

    
    # write structure in python code format to a text file
    with fs.File('BidiBrackets.py.txt').open(mode='w') as fp:
        fp.write("[\n")
        for r in o.rows():
                fp.write("\t[0x%s, 0x%s, '%s'],\n" % tuple(r.ii(0,1,2)))
        fp.write("]\n")
    


Here's an example that's maybe a little simpler and better-commented.

**Example 2**
    
    from pyrox.base import pdq, url
    
    # get some data to work with
    r = url.open('ftp://ftp.ncdc.noaa.gov/pub/data/noaa/country-list.txt')
    
    # create a Query from the text at a url
    q = pdq.Query(r.content, encoding=r.charset or 'utf-8')
    
    # take a peek at the top few lines of text
    q.peek()
    
    # Split the lines of text. NOTE that q.data becomes a list of strings.
    q.data = q.data.splitlines()
    
    # peek is going to print each string, so it'll look the same as before
    q.peek(5)
    
    # Get rid of any white lines. The where clause (below) is a callable;
    # r is an object representing the row; r.v is the value of the whole
    # row; the lambda returns True (delete me!) if the stripped row is ''.
    q.delete(where=lambda r: r.v.strip()=='')
    q.peek(4)
    
    # Split each row's value (each line) into a list with two parts: the
    # two-letter country code, and a country name that may include spaces.
    # Remember: these methods calls the lambda once for each row, r - so
    # here (for update) each row will become a list with the two values.
    q.update(lambda r: [r.v[:12], r.v[12:]])
    
    # Now the second column will need to have trailing spaces stripped.
    # Also, you've probably noticed by now that these methods return self,
    # so append the peek() to the end of the statement.
    q.update(lambda r: [r.v[0].strip(), r.v[1].strip()]).peek()
    
    #
    # NOTE:
    # The delete and update methods operate on the data their Query contains,
    # but select statements create a copy and return it as a new Query. So
    # does the sort() method, so it can be called inline.
    #
    qswitch = q.select(lambda r: [r[1], r[0]]).sort()
    
    # compare
    q.peek(5)
    qswitch.peek(5)
    
    #
    
