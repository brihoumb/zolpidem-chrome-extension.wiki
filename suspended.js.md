## Functions

<dl>
<dt><a href="#getURLParameter">getURLParameter(sParam)</a> ⇒ <code>string</code></dt>
<dd><p>Retrieve the parameter from the url.</p>
</dd>
<dt><a href="#getURL">getURL()</a> ⇒ <code>string</code></dt>
<dd><p>Retrieve the original url from the parameter.</p>
</dd>
<dt><a href="#restore">restore()</a></dt>
<dd><p>Change the current suspended tab to the original website.</p>
</dd>
</dl>

<a name="getURLParameter"></a>

## getURLParameter(sParam) ⇒ <code>string</code>
Retrieve the parameter from the url.

**Kind**: global function
**Returns**: <code>string</code> - - the value for the parameter otherwise null.
**Author**: https://stackoverflow.com/a/22607328/7178091

| Param | Type | Description |
| --- | --- | --- |
| sParam | <code>string</code> | the requested parameter. |

<a name="getURL"></a>

## getURL() ⇒ <code>string</code>
Retrieve the original url from the parameter.

**Kind**: global function
**Returns**: <code>string</code> - - the original url of the tab.
<a name="restore"></a>

## restore()
Change the current suspended tab to the original website.

**Kind**: global function