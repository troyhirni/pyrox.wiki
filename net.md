

## data.url

Parse URLs; Retrieve and work with URL content.



## data.url.UParse
URL Parsing.



##### url.parse function
Parse a given url string and return url parts as a dict. This may be
useful when connecting through sockets to various services.

    url.parse(
      "irc://Nick:MyPass@irc.undernet.org:6697##chat1,#chan2"
    )
    
    >>> {
      'query'   : '', 
      'netloc'  : 'Nick:MyPass@irc.undernet.org:6697', 
      'port'    : 6697, 
      'scheme'  : 'irc', 
      'username': 'Nick', 
      'fragment': '#chat1,#chan2', 
      'host'    : 'irc.undernet.org', 
      'path'    : '', 
      'password': 'MyPass'
    }



##### url.open function

The url.open() function uses the urllib open() method to open a given
url string. (It's not necessary to parse the url before passing it to
the open function.)

The response is wrapped in a UResponse object.
 
    r = url.open(
      "http://duckduckgo.com?q=python"
    )
    
    # response methods
    r.getcode()    # eg 200
    r.geturl()     # http://duckduckgo.com
    
    # properties
    r.maintype     # eg text
    r.subtype      # eg html
    r.contenttype  # eg text/html
    r.charset      # eg utf-8
    
    # the full response content is stored as a read-only property
    r.content
    
    # message info
    m = r.info()
    m.keys()
    m.items()
    m.is_multipart()
    m.get_boundary()
    




## data.url.UResponse
Response object for the url.open() function.


##### UResponse.__init__(self, *a, **k)
Initialize. Pass arguments and keyword args as to urlreq.urlopen().

##### UResponse.getcode(self)
Response code.

##### UResponse.geturl(self)
The actual URL of the resource retrieved.

##### UResponse.info(self)
Message objects, as returned by python's urlopen().

##### UResponse.param(self, name)
Param, as from the info Message object.




