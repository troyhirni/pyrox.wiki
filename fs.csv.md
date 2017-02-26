The `ReadCoder()` class is a utility for reading streams even if you don't necessarily know whether the stream will produce bytes or unicode text.


```python

from px.fs import csv
import io


# streams
bstrm = lambda: io.BytesIO(b"1,2,3\n4,5,6\n7,8,9\n")
ustrm = lambda: io.StringIO(u"1,2,3\n4,5,6\n7,8,9\n")


#
# CHECK LINE-CODER
#

# bytes to bytes
rc = csv.ReadCoder(bstrm(), encode='utf8')
type(rc.next())
rc.seek(0)
rc.next()
rc.read()


# bytes to text
rc = csv.ReadCoder(bstrm(), decode='utf8')
type(rc.next())
rc.seek(0)
rc.next()
rc.read()


# text to bytes
rc = csv.ReadCoder(ustrm(), encode='utf8')
type(rc.next())
rc.seek(0)
rc.next()
rc.read()


# text to text
rc = csv.ReadCoder(ustrm(), decode='utf8')
type(rc.next())
rc.seek(0)
rc.next()
rc.read()


#
# CHECK CSV-READER
#

from px.fs import csv
import io

# bytes
bstrm = lambda: io.BytesIO(b"1,2,3\n4,5,6\n7,8,9\n")
r = csv.CSVReader(bstrm(), encoding='utf8')
r.next()

r = csv.CSVReader(bstrm())
r.next()


# unicode
ustrm = lambda: io.StringIO(u"1,2,3\n4,5,6\n7,8,9\n")
r = csv.CSVReader(ustrm(), encoding='utf8')
r.next()

r = csv.CSVReader(ustrm())
r.next()


#
# CSV-WRITER
#

from px.fs import csv
import io

data = [['1', '2', '3'], ['4','5','6']]

b = io.BytesIO()
w = csv.CSVWriter(b)
w.write(data)

```
