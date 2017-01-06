## Modules

<dl>
<dt><a href="#module_myplugin">myplugin</a> : <code>function</code></dt>
<dd><p>MyPlugin IITC plugin.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#wrapper">wrapper(plugin_info)</a></dt>
<dd><p>Closure function for Portals-in-Polygon.
<br>
Standard IITC wrapper pattern used to create the plugin&#39;s closure when
&quot;installed&quot; using <code>document.createElement(&quot;script&quot;.appendChild(document.createTextNode(&#39;(&#39;+ wrapper +&#39;)(&#39;+JSON.stringify(info)+&#39;);&#39;));</code></p>
</dd>
<dt><a href="#exp_module_helloDialog--window.plugin.myplugin.helloDialog">window.plugin.myplugin.helloDialog()</a> ⏏</dt>
<dd><p>Sample plugin method.  This one opens an IITC dialog.</p>
</dd>
<dt><a href="#exp_module_setup--window.plugin.myplugin.setup">window.plugin.myplugin.setup()</a> ⏏</dt>
<dd><p>Setup function called by IITC.</p>
</dd>
</dl>

<a name="module_myplugin"></a>

## myplugin : <code>function</code>
MyPlugin IITC plugin.

<a name="wrapper"></a>

## wrapper(plugin_info)
Closure function for Portals-in-Polygon.
<br>
Standard IITC wrapper pattern used to create the plugin's closure when
"installed" using `document.createElement("script".appendChild(document.createTextNode('('+ wrapper +')('+JSON.stringify(info)+');'));`

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| plugin_info | <code>Object</code> | Object containing Greasemonkey/Tampermonkey information about the plugin. |
| plugin_info.script | <code>string</code> | Greasemonkey/Tampermonkey information about the plugin. |
| plugin_info.script.version | <code>string</code> | GM_info.script.version. |
| plugin_info.script.name | <code>string</code> | GM_info.script.name. |
| plugin_info.script.description | <code>string</code> | GM_info.script.description. |

