#Roxy URL Conventions
Roxy uses the following convention out of the box for URL rewriting.

<pre>
http://server:port/controller/function.format

controller - the name of a controller to execute $roxy/app/controller/controller.xqy
function - the name of a function within controller to execute
format - the format in which to render results (html, json, txt)
</pre>
Roxy will then call the specified function within the specified controller.

**Example:**
<pre>
http://server:port/search/find.html
    Will call the find() function of the search controller.
    The output of find() is passed to the html view: /src/app/views/search/find.html.xqy
</pre>

If you don't provide a function then main() is assumed.

**Example:**
<pre>
http://server:port/search.html
    Will call the main() function of the search controller.
    The output of main() is passed to the html view: /src/app/views/search/main.html.xqy
</pre>

If you don't provide a format, HTML is assumed. This default can be changed in /src/app/config/config.xqy

**Example:**
<pre>
http://server:port/search
    Will call the main() function of the search controller.
    The output of main() is passed to the html view: /src/app/views/search/main.html.xqy
</pre>

## Verbs
Roxy uses HTTP verbs to determine whether to run your query in update or query mode. See the [MarkLogic docs](http://docs.marklogic.com/5.0doc/docapp.xqy#display.xqy?fname=http://pubs/5.0doc/xml/dev_guide/transactions.xml) for more information on query vs update mode.

Roxy uses the following conventions for HTTP verbs:

<table>
  <tr>
  	<th>VERB</th>
  	<th>QUERY MODE</th>
  </tr>
	<tr>
	 <td>GET</td><td>query</td>
	</tr>
	<tr>
	 <td>POST</td><td>update</td>
	</tr>
	<tr>
	 <td>PUT</td><td>update</td>
	</tr>
</table>

#OVERRIDING ROXY URL ROUTES
It is possible to extend or replace the default routing built into Roxy by editing src/app/config/config.xqy.

## Extending the Routes for URL rewriting
<pre>
declare variable $ROXY-ROUTES :=
  &lt;routes xmlns="http://marklogic.com/appservices/rest"&gt;
    &lt;request uri="^/my/awesome/route" /&gt;
    {
      $def:ROUTES/rest:request
    }
  &lt;/routes&gt;;
</pre>

## Replacing the Routes for URL rewriting with your own
<pre>
declare variable $ROXY-ROUTES :=
  &lt;routes xmlns="http://marklogic.com/appservices/rest"&gt;
    &lt;request uri="^/my/awesome/route" /&gt;
  &lt;/routes&gt;;
</pre>

## Route Structure 
To write your own rewriting routes, add &lt;request&gt; elements, using this structure: 

### Request elements
Each request element corresponds to an individual URI pattern that you want to configure. 

### request/@uri attribute
The uri attribute on the request element is a regular expression pattern that incoming requests will be matched against. The [fn:matches()](http://community.marklogic.com/pubs/5.0/apidocs/StringBuiltins.html#fn:matches) function will be used to compare the pattern to incoming URIs. The pattern may use parentheses. 

### request/@endpoint
The endpoint attribute specifies the rewritten URL. If patterns were used in the uri attribute pattern, the values captured in them can be use in the new URL. Example:

<pre>&lt;request uri="^/(css|js|images)/(.*)" endpoint="/public/$1/$2"/&gt;</pre>

If the endpoint attribute is not present, the rewriter will not alter the URL. This is useful for specifying URLs that should be excluded from rewriting. 

### request/@redirect
The redirect attribute tells the browser to redirect its request to a different URL. Note that the revised URL will be sent to the client, and the browser will display the new URL. 

### request/uri-param 
To convert parts of the URI into URI parameters for the module that will handle the request, add uri-param child elements under the request. Example:

<pre>&lt;request uri="^/book/view(\.?\w*)/(\d+)" endpoint="/book/view$1"&gt;
  &lt;uri-param name="id"&gt;$2&lt;/uri-param&gt;
&lt;request&gt;</pre>

The uri-param element may optionally have a default attribute, providing a default value for the URI parameter. 

### request/http/@method
The http child element's method attribute makes the request only match HTTP requests made with that verb. This allows the same URL to direct requests differently for GET and POST requests. All HTTP verbs are supported. 

### Example
Here's an example showing all of the above:

<pre>declare variable $c:ROXY-ROUTES := 
  &lt;routes xmlns="http://marklogic.com/appservices/rest"&gt;
    &lt;request uri="^/book/(\d+)" redirect="/book/view"&gt;
      &lt;uri-param name="id"&gt;$1&lt;/uri-param&gt;
      &lt;http method="GET"/&gt;
      &lt;http method="HEAD"/&gt;
    &lt;/request&gt;
    &lt;request uri="^/book/(\d+)" endpoint="/roxy/update-router.xqy"&gt;
      &lt;uri-param name="controller"&gt;book&lt;/uri-param&gt;
      &lt;uri-param name="func"&gt;update&lt;/uri-param&gt;
      &lt;uri-param name="id"&gt;$1&lt;/uri-param&gt;
      &lt;http method="PUT"/&gt;
    &lt;/request&gt;
    &lt;request uri="^/book/(\d+)" redirect="/book/delete"&gt;
      &lt;uri-param name="id"&gt;$1&lt;/uri-param&gt;
      &lt;http method="DELETE"/&gt;
    &lt;/request&gt;
    { $def:ROXY-ROUTES/rest:request }
  &lt;/routes&gt;
;</pre>
