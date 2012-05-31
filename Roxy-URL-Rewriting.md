#OVERRIDING ROXY URL ROUTES
This page contains instructions for extending or replacing the default routing built into Roxy.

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