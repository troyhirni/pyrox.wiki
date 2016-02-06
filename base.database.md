# base.database

A wrapper for DB-API 2.0 database access. This class facilitates cross-dbms, cross-python-version access to database functionality.

*Example*

    from base import database
    db = database.Database(path="my.db", module='sqlite3')
    db.open()
    db.execute('create table Test(id, value)')
    db.execute('insert into Test values (1, "foo")')
    cc = db.execute('select * from Test')
    cc.fetchall()


# Config Files
The purpose of the database.Database class is in the flexibility to use the same code for various db management systems. This requires the use of a config file, which must be customized to the needs of any given DBMS. 

Here's a config file for sqlite3, the default dbms.

sqlite3.conf

    {
      "module" : "sqlite3",
      "path" : "test.db",
      "autoinit" : 1,
      "sql" : {
        "create" : [
           "create table Test (id, foo)"
        ],
        "op" : {
          "addfoo" : "insert into Test values (?, ?)",
          "allfoo" : "select * from Test"
        }
      }

Here's python code to use it:

    db = database.Database("sqlite3.conf")
    db.open()
    
    # since autoinit evaluates to True, the table from 
    # the "create" section of "sql" has been created
    db.query('select * from Test').fetchall()
    
    # use the Database.opq() method to execute an op query
    db.opq('addfoo', (1, 'one'))
    db.opq('addfoo', (2, 'two'))
    db.commit()
    
    # also use the opq() method to extract data
    db.opq('allfoo').fetchall()


This construction makes it possible to distribute an application for different DB management systems by providing a config file for each.

