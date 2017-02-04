
** this is currently just a scratch-pad **
There's currently no doc here, just a few notes to myself.
I plan to remove the notes and add documentation someday.
To make up for it, enjoy these :dancing_women: 


# data package



### data.Cursor

For these examples, use this random data:

    
    import random
    TESTDATA = [[random.random()*10000 for x in range(0,3)] for y in range(0,20)]
    

    
    from pyrox.data import cursor
    c = cursor.Cursor(TESTDATA)
    
    # collect and display the data
    result = []
    
    # loop through cursor showing param values and storing them in result
    for prm in c:
      print(prm.v)
      result.append(prm.v)
    

##### select only lists where the 2nd value is less than 4000.

    
    c = cursor.Cursor(TESTDATA, where=lambda r: r.v[1] < 4000.0)
    
    # collect and display the data
    result = []
    
    # loop through cursor showing param values and storing them in result
    for prm in c:
      print(prm.v)
      result.append(prm.v)



##### an example/test function

    
    def TEST(data=None, **k):
      if 'file' in k:
        with open(k['file']) as fp:
          c = Cursor(fp)
          for line in c.gen:
            print ("%s : %s" % (str(line.i), line))
      
      else:
        c = Cursor(data, **k)
        for line in c.gen:
          print ("%s : %s" % (str(line.i), line))
    
    
    def TEST_GRID(r=10, c=3):
      import random
      return [
        [random.random()*10000 for x in range(0,c)] for y in range(0,r)
      ]
    
    TEST(TEST_GRID)
    


### IDEA:

##### Maybe the Cursor needs some kind of preprocessing command.
When text is imported line by line, especially for a large - for 
example, csv - file, the where=lambda won't be able to assess the
individual fields without first parsing the line to break it into
individual fields. Right? So there are three choices:

1. split the line, clean it up, convert the text representations of
numbers, dates, etc... to their corresponding comparison values, and
then do the comparison to determine whether the to select that line
to be "yielded" by the generator. But should the where clause be
responsible for initialization of the raw data? Isn't that a lot to
ask people to put into a single lambda? Even if it's not, I find the
idea somehow off-putting.

2. send an additional keyword arg to the cursor in cases where the 
data needs some preprocessing; let that callback pre-process each 
line first, before the where callback has a chance to see it; This
seems more reasonable and self-documenting. I'd use `all` as the
keyword and a callback as the value; the word 'all' indicates an act
that doesn't make use of a 'where' clause.

3. A new keyword that indicates both preprocessing and selection? I 
suppose it would save a little time - as much as it takes to get one
callback going - that could really add up for large file input. Well,
I'll have to do some benchmarking, I guess. I also need a keyword.
Maybe 'import'? No, that belongs to python syntax... I'd rather avoid
it. I guess 'proc' isn't too bad... or 'preproc'... but they don't
indicate selection of the line for yielding.

OK, here's a picture...

    # written as normal code
    p = Param("11 99 foo 2017-01-24 zoinks!")
    
    # this splits the actual p.v value - it's done, regardless of
    # what else happens. it's 'preprocessed'
    p.split()
    
    # now compare and return True of False
    return p.fn(lambda o: int(p.v[0]) < int(p.v[1]))
    
    
    ### Written as for a lambda (with the same param, p)
    use=lambda r: r.split().lt(int(p[0]), int(p[1]))
    
I like that keyword 'use' because it can indicate a boolean (do I use
this row?) and a change in the data from 'unusable' status to a form
in which I can actually use it.

Time to test this!


