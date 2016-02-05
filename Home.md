# The pyrox Project

The pyrox project contains experimental work. It's a place for me to romp. It's an attempt to find my own kind of perfection in the structure and function of a basic python utility package. 

The contents of pyrox are subject to frequent and sweeping changes. If I ever come to feel that a certain module is relatively stable, I'll place it in my pyro project and will give pyro a version update. Regardless of that, though, anything in pyrox will always be subject to change.

The contents are determined by whatever's on my mind. What's currently on my mind is an attempt to import code I've written in the past into the pyro project, and to structure that imported code is such a way as to be easy to understand and fun to use both in the interpreter and as part of larger projects. Oh.. and from the command line (though I haven't started addressing that yet).


## The pyrox.base package
The base package is intended to provide very basic data and functionality.

### Package Goals:

* rely only on built-in python modules and functions
* work in both python 2 and 3
* give special attention to unicode issues


### Modules

* [base](https://github.com/troyhirni/pyrox/wiki/base) includes basic functional needs, likely to be needed by many modules.
* [base.database](https://github.com/troyhirni/pyrox/wiki/base.database) class wrapper for DB-API-2 database modules, meant to facilitate flexible use of various dbms.
* [base.dom](https://github.com/troyhirni/pyrox/wiki/base.dom) a tolerant dom parser (partial implementation) intended mainly for data mining.
* [base.fmt](https://github.com/troyhirni/pyrox/wiki/base.fmt) provides classes that return text and data in basic python formatting, json, and other useful formats
* [base.fs](https://github.com/troyhirni/pyrox/wiki/base.fs) basic file system functionality with Dir, File and Zip classes
* [base.pdq](https://github.com/troyhirni/pyrox/wiki/base.pdq) Python Data Query, to import unicode database data
* [base.prompt](https://github.com/troyhirni/pyrox/wiki/base.prompt) command line input
* [base.scan](https://github.com/troyhirni/pyrox/wiki/base.scan) text or byte scanning
* [base.text](https://github.com/troyhirni/pyrox/wiki/base.text) text object for unicode text and encoded bytes, with basic encoding detection
* [base.udata](https://github.com/troyhirni/pyrox/wiki/base.udata) extended Unicode Database information access
* [base.url](https://github.com/troyhirni/pyrox/wiki/base.url) parse or open urls

