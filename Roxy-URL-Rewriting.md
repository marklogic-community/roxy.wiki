#Roxy URL Conventions
For MVC and Hybrid applications, Roxy uses the following convention out of the box for URL rewriting.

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

If you don't provide a function the default function is assumed. This is typically main(), but [can be overridden in src/app/config/config.xqy](https://github.com/marklogic/roxy/wiki/Overriding-Roxy-Options). 

**Example:**
<pre>
http://server:port/search.html
    Will call the main() function of the search controller.
    The output of main() is passed to the html view: /src/app/views/search/main.html.xqy
</pre>

If you don't provide a format, HTML is assumed. This default [can be changed in `/src/app/config/config.xqy`](https://github.com/marklogic/roxy/wiki/Overriding-Roxy-Options)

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
	 <td>HEAD</td><td>query</td>
	</tr>
	<tr>
	 <td>POST</td><td>update</td>
	</tr>
	<tr>
	 <td>PUT</td><td>update</td>
	</tr>
	<tr>
	 <td>DELETE</td><td>update</td>
	</tr>
</table>

#OVERRIDING ROXY URL ROUTES
It is possible to extend or replace the default routing built into Roxy by editing `src/app/config/config.xqy`.

## Extending the Routes for URL rewriting
The built-in rules provide mappings for the controller/function routing and for the css, images, and js directories under public. If you want to supplement that, you can add your own rules before the built-in ones are included. For example, suppose you want to put the [MarkLogic Visualization Widgets](http://developer.marklogic.com/products/visualization-widgets) into your public directory in a directory called mlviz and that you want a public/html directory with simple html pages in it. 
<pre>
declare variable $ROXY-ROUTES :=
  &lt;routes xmlns="http://marklogic.com/appservices/rest"&gt;
    &lt;request uri="^/mlviz/(.*)" endpoint="/public/mlviz/$1"/&gt;
    &lt;request uri="^/html/(.*)" endpoint="/public/html/$1"/&gt;
    {
      $def:ROXY-ROUTES/rest:request
    }
  &lt;/routes&gt;;
</pre>

## Replacing the Routes for URL rewriting with your own
In other cases, you might want to replace the built-in routes with your own set. In that case, you would delete the reference to $def:ROXY-ROUTES/rest:request and just add your own routes. You might do this if you've decided to use a different way of mapping from URIs to XQuery functions. 

Here's the mlviz example again, but this time with the default routes removed. As written, the Visualization Widgets are the only URLs this will handle. 
<pre>
declare variable $ROXY-ROUTES :=
  &lt;routes xmlns="http://marklogic.com/appservices/rest"&gt;
    &lt;request uri="^/mlviz/(.*)" endpoint="/public/mlviz/$1"/&gt;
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
;
</pre>


## Ruby on Rails style Resources

We implemented resource routing to mimic what Ruby on Rails does. See [Here](http://guides.rubyonrails.org/routing.html#resource-routing-the-rails-default) for the Rails documentation

This table describes the 7 different routes that automatically map to a resource. This example is for a photos controller.xqy

<table>
  <tbody><tr>
    <th><span class="caps">HTTP</span> Verb </th>
    <th>Path            </th>
    <th>action </th>
    <th>used for                                   </th>
  </tr>
  <tr>
    <td><span class="caps">GET</span>          </td>
    <td>/photos           </td>
    <td>index    </td>
    <td>display a list of all photos                 </td>
  </tr>
  <tr>
    <td><span class="caps">GET</span>          </td>
    <td>/photos/new       </td>
    <td>new      </td>
    <td>return an <span class="caps">HTML</span> form for creating a new photo </td>
  </tr>
  <tr>
    <td><span class="caps">POST</span>         </td>
    <td>/photos           </td>
    <td>create   </td>
    <td>create a new photo                           </td>
  </tr>
  <tr>
    <td><span class="caps">GET</span>          </td>
    <td>/photos/:id       </td>
    <td>show     </td>
    <td>display a specific photo                     </td>
  </tr>
  <tr>
    <td><span class="caps">GET</span>          </td>
    <td>/photos/:id/edit  </td>
    <td>edit     </td>
    <td>return an <span class="caps">HTML</span> form for editing a photo      </td>
  </tr>
  <tr>
    <td><span class="caps">PUT</span>          </td>
    <td>/photos/:id       </td>
    <td>update   </td>
    <td>update a specific photo                      </td>
  </tr>
  <tr>
    <td><span class="caps">DELETE</span>       </td>
    <td>/photos/:id       </td>
    <td>destroy  </td>
    <td>delete a specific photo                      </td>
  </tr>
</tbody></table>

To create a resource for photos in Roxy simple edit `src/app/config/config.xqy` like so
<pre>
(: this goes in src/app/config/config.xqy :)

import module namespace def = "http://marklogic.com/roxy/defaults" at "/roxy/config/defaults.xqy";
declare namespace rest = "http://marklogic.com/appservices/rest";

...

declare variable $c:ROXY-ROUTES := 
  &lt;routes xmlns="http://marklogic.com/appservices/rest"&gt;
    &lt;request resource="photos" /&gt;
    { $def:ROXY-ROUTES/rest:request }
  &lt;/routes&gt;
;
</pre>

Now you need to edit your `src/app/controllers/photos.xqy` controller to support the following methods:

<pre>
(: this goes in src/app/controlles/photos.xqy :)

declare function c:index()
{
  (: list all of your photos :)
};

declare function c:new()
{
  (: return a form to create a new photo :)
};

declare function c:create()
{
  (: create a new photo from the given HTTP request parameters :)
};

declare function c:show()
{
  (: return the photo with the given id :)
  let $id := req:get("id")
  ...
};

declare function c:edit()
{
  (: return a form to edit the photo with the given id :)
  let $id := req:get("id")
  ...
};

declare function c:update()
{
  (: update the photo with the given id :)
  let $id := req:get("id")
  let $body := xdmp:get-request-body()
  ...
};

declare function c:destroy()
{
  (: delete the photo with the given id :)
  let $id := req:get("id")
  ...
};
</pre>

#Using Your Own Rewriter
If the provided rewriter doesn't do what you want, you have the option to by-pass it. You can write your own rewriter module, then in deploy/build.properties set the url-rewriter property to point to it. Put your module  outside the src/roxy directory to upgrades easy. 

    # in deploy/build.properties
    url-rewriter=/app/rewriter.xqy

The next time you bootstrap, your app server will start using your new rewriter. 