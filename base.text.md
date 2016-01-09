Provides a simple Text class that stores its encoding along with the text. This is probably useless to most people, but I've found need of it, so others may, too.

**Example**

    from pyrox.base import text
    t = text.Text('Hello, World!', encoding='utf_16')
    t.encoding
    t.text
    t.bytes
    

