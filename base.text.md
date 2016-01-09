Provides a simple Text class that stores its encoding along with the text. This is probably useless to most people, but I've found need of it, so others may, too.

**Example**

    from pyrox.base import text
    t = text.Text('Hello, World!', encoding='utf_16')
    t.encoding
    t.text
    t.bytes
    
    # an example of automatic encoding detection; this works because there's a BOM in utf_16.
    t2 = text.Text( t.bytes )
    print (t.text)
    
    # another example of encoding detection that relies on "charset=<encoding>"
    t3 = text.Text('<html><meta charset="utf-8"/></html>')
    t3.encoding
    

