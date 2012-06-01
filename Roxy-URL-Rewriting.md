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
declare variable $ROXY-OPTIONS :=
  &lt;options&gt;
    &lt;routes&gt;
      &lt;rest:request uri="^/my/awesome/route" /&gt;
      {
        $def:ROUTES/rest:request
      }
    &lt;/routes&gt;
  &lt;/options&gt;;
</pre>

## Replacing the Routes for URL rewriting with your own
<pre>
declare variable $ROXY-OPTIONS :=
  &lt;options&gt;
    &lt;routes&gt;
      &lt;rest:request uri="^/my/awesome/route" /&gt;
    &lt;/routes&gt;
  &lt;/options&gt;;
</pre>