# OVERRIDING DEFAULTS
Several aspects of Roxy can be configured via XML. The default configuration values for Roxy are located in `/src/roxy/config/defaults.xqy`.

If you wish to override any of the values in defaults.xqy then you need to edit `/src/app/config/config.xqy`.

Simply include the xml elements you wish to override in `$ROXY-OPTIONS`.

# EXAMPLES

## Changing the default controller
<pre>
declare variable $ROXY-OPTIONS :=
  &lt;options&gt;
    &lt;default-controller&gt;mycontroller&lt;/default-controller&gt;
  &lt;/options&gt;;
</pre>

## Changing the default controller and function
<pre>
declare variable $ROXY-OPTIONS :=
  &lt;options&gt;
    &lt;default-controller&gt;mycontroller&lt;/default-controller&gt;
    &lt;default-function&gt;myfunction&lt;/default-function&gt;
  &lt;/options&gt;;
</pre>

## Changing the layout to three column
<pre>
declare variable $ROXY-OPTIONS :=
  &lt;options&gt;
    &lt;default-layouts&gt;
      &lt;layout format="html"&gt;two-column&lt;/layout&gt;
    &lt;/default-layouts&gt;
  &lt;/options&gt;;
</pre>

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