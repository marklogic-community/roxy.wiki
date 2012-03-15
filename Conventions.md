Roxy uses conventions to route requests to functions within XQuery modules. The convention is based on the URL requested.

It looks like:

http://server:port/controller/function.format

Roxy will then call the specified function within the specified controller.


```
Example:

http://server:port/search/find.html
    Will call the find() function of the search controller.
    The output of find() is passed to the html view: /src/app/views/search/find.html.xqy
```

If you don't provide a function then main() is assumed.
```
Example:

http://server:port/search.html
    Will call the main() function of the search controller.
    The output of find() is passed to the html view: /src/app/views/search/main.html.xqy
```

If you don't provide a format, HTML is assumed. This default can be changed in /src/app/config/config.xqy
```
Example:

http://server:port/search
    Will call the main() function of the search controller.
    The output of find() is passed to the html view: /src/app/views/search/main.html.xqy
```