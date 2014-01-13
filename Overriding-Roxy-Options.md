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
      &lt;layout format="html"&gt;three-column&lt;/layout&gt;
    &lt;/default-layouts&gt;
  &lt;/options&gt;;
</pre>

## Adding or Overriding mime types
When making an MVC request (app-type = mvc or hybrid), the response type is based on the format of the request. For html, xml, json and text, the response type is the mime type associated with the format. For other formats, the response type is set to the format itself. If you want to override these types, or add additional formats with correct types, add a formats section to $ROXY-OPTIONS. 
<pre>
  &lt;options&gt;
    &lt;formats&gt;
      &lt;format name="foo" type="application/bar"/&gt;
    &lt;/formats&gt;
  &lt;/options&gt;;
</pre>

With these options in place, here are the response types for various formats:
- xml: application/xml
- foo: application/bar
- my-format: my-format

