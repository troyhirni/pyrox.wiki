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

