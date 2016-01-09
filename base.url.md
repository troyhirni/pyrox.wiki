Use the open() function to open URLs. Returns a UResult object.

### Example

    from pyrox.base import url
    r = url.open('https://github.com')
    r.charset
    html = r.content
    


Use the parse() function to break url strings to their component parts.

### Example

    d = url.parse('ftp://myUserName@ftp.example.com/path/file.txt')
    print (d)
    


