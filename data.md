
### data.Cursor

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
    

OK, now pretend this is really important data but you only want rows where the middle value is less than 4000. Remember... It's important!

    c = cursor.Cursor(TESTDATA, where=lambda r: r.v[1] < 4000.0)
    
    # collect and display the data
    result = []
    
    # loop through cursor showing param values and storing them in result
    for prm in c:
      print(prm.v)
      result.append(prm.v)
    

