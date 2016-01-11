A useful utility for importing text, splitting it into arrays, and manipulating the data as needed. It's still a bit quirky, but I'm going to post the example anyway. I'll try to perfect it and add documentation soon.


**Example**
    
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
    
    # Now the two column will need to have trailing spaces stripped.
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
    
