# The pyrox module

The pyrox module defines classes and functions that represent the 
barest necesities; features likely to be needed by nearly all project
subpackages and modules.

### Imported definitions

To satisfy the goal of unicode support in both major versions of
python, basestring and unicode are defined as str when running in
python 3. All coding within the project specifies unichr, unicode,
or basestring as appropriate (even though in 3 they're all equal to 
str).

    
    try:
      basestring
    except:
      basestring = unicode = str
      unichr = chr
    


Global variables that may need to change across the package are also
set here:


    DEF_INDENT = 2
    DEF_ENCODE = 'utf_8'


An AUTO_DEBUG global is also set to True for development, and False 
for release versions. When set to True, the dev module's debug()
function is called so that extensive exception information is always
displayed.

    
    AUTO_DEBUG = True
    

### Classes

** coming soon **

