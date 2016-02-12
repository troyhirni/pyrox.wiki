Provides a simple Text class that stores its encoding along with the text. This is probably useless to most people, but I've found need of it, so others may, too.

**Examples - Text**

    from pyrox.base import text
    t = text.Text(u'Hello, World!', encoding='utf_16')
    t.encoding
    t.text
    t.bytes
    
    # an example of automatic encoding detection; this works because there's a BOM in utf_16.
    t2 = text.Text( t.bytes )
    t2.encoding
    print (t.text)
    
    # another example of encoding detection that relies on "charset=<encoding>"
    t3 = text.Text('<html><meta charset="utf-8"/></html>')
    t3.encoding
    t3.text # returns unicode string
    t3.bytes # returns utf8-encoded bytes
    
    # you can also pass a unicode string without specifying encoding
    tu = text.Text(u'Kids prefer cheese over fried green spinach.')
    
    # note that in this case, encoding defaults to DEF_ENCODE (utf-8)
    tu.encoding # returns 'utf8'
    
    # However.... you can pass an encoding with your unicode string to control
    #             the encoding of bytes.
    tu2 = text.Text(u'I want utf_32 bytes!', encoding='utf_32')
    tu2.encoding
    tu2.bytes # returns bytes encoded as utf_32
    
    # What you can NOT do is pass bytes with an encoding that doesn't fit.
    # In the given example, ASCII text is given with 
    text.Text("This will raise an exception!", encoding='utf_16')
    

