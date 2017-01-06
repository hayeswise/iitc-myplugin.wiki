#Introduction
If you have some basic software development skills, you can probably develop your own [Ingress Intel Total Conversion (IITC)](https://iitc.me/) plugin.  This wiki describes the essential elements of an IITC plugin.  You can use the [MyPlugin](https://github.com/hayeswise/iitc-myplugin/blob/master/myplugin.user.js) example as a skeleton for developing your own IITC plugin. I also recommend that you look at other IITC plugins as well -- one or more of them might have the bits of code that will help you achieve your goals. 
 
# Development Tools
You can develop IITC plugins outside of the IITC development environment.  I personally use Notepad++ for editing and  GitHub Desktop for loading my files into GitHub.  You can also edit directly in Greasmonkey and Tampermonkey.  They both will highlight syntax issues - you can do your editing there and save then periodically save your updated plugin to a local file.

If want to develop inside the IITC development environment, see the [IITC GitHub page](https://github.com/iitc-project/ingress-intel-total-conversion/). Consider using the IITC development environment if you want to you plugin to be part of the standard IITC distribution.

# Greasemonkey and Tampermonkey
_Greasemonkey is a Mozilla Firefox extension that allows users to install scripts that make on-the-fly changes to web page content after or before the page is loaded in the browser._ [Wikipedia](https://en.wikipedia.org/wiki/Greasemonkey)

Tampermonkey is similar except that it is a Chrome extension.

# Basic Plugin Skeleton
The [MyPlugin](https://github.com/hayeswise/iitc-myplugin/blob/master/myplugin.user.js) script contains the essential elements of an IITC plugin along with some code to add a control (link) to the IITC tool box that, when you click on it, causes a "Hello" dialog box to open.

The plugin contains comments describing the various sections of the code.  You can read them inline or read the descriptions below.  The sample plugin is just under 100 lines of code.  However, if you remove the descriptive comments, and blank lines, there's just under 55 lines.

## Greasemonkey/Tampermonkey Metadata
The Greasemonkey and Tampermonkey metadata are the first items in the file and occur between the 

    // ==UserScript==

and

    // ==/UserScript==`

For example:

    // ==UserScript==
    // @id             iitc-plugin-myplugin@hayeswise
    // @name           IITC plugin: My Plugin
    // @category       Info
    // @version        1.2016.12.16
    // @namespace      https://github.com/hayeswise/iitc-myplugin
    // @description    Plugin description goes here.
    // @updateURL      https://github.com/hayeswise/myplugin/raw/master/myplugin.user.js
    // @downloadURL	   https://github.com/hayeswise/myplugin/raw/master/myplugin.user.js
    // @include        https://*.ingress.com/intel*
    // @include        http://*.ingress.com/intel*
    // @match          https://*.ingress.com/intel*
    // @match          http://*.ingress.com/intel*
    // @author         Hayeswise
    // @grant          none
    // ==/UserScript==

Leave the `@include` values and `@match` values as is and change every thing else.

If you do not have a repository, like GitHub, to store your file, remove the `@updateURL` and `@downloadURL` lines.

For the `@version` value, I like to use the following format:

    <major version number>.<YYYY>.<MM>.<DD>

This is a simple approach and only becomes an issue if you are making multiple releases of your file on the same day.

The `@name` value and `@version` value will be displayed in the "About IITC" dialog.  If you put the "IITC Plugin:" in the name, it will be stripped when displayed in the "About IITC" dialog.

Choose a unique `@namespace` (which can be any value).  The combination of the name and namespace create a unique identifier for the script.   This will allow two scripts with the same name, but different namespaces, to exist within the Greasmonkey/Tampermonkey environment.

`@category` is used to categorize the plugin on the list of (IITC plugins)[https://iitc.me/desktop/].  If your plugin is not part of the IITC distribution, this line is optional.

You can read more about the metadata keys and values at the Greasemonkey Wiki, (Metadata Block)[https://wiki.greasespot.net/Metadata_Block] page.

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


## Add Script To The Web Page

# Additional Topics

## Minimizing Ingress Server Load
When developing your scripts, you want to minimize the impact on the Ingress servers.  Ingress server logs should detect no more additional activity than what a person would typically be being doing. I recommend that you read the [IITC FAQ](http://iitc.jonatkins.com/?page=faq).  If you search around, you can find an email sent to one plugin author to stop using his/her plugin or risk an account ban.

## Useful Global Attributes and Methods
...`windows.portals`, etc...

## Saving Data Between Sessions
...localStorage...

## Using Sync

