<pre>
var cartoon = {"george jetson":{"son":"elroy","daughter":"judy"} }
Use the Object constructor to convert a string to an object:

cartoon["george jetson"].son = Object(cartoon["george jetson"].son)
Then bind the sibling value:

cartoon["george jetson"].son.sister = cartoon["george jetson"].daughter
And use toString to get the original value:

cartoon["george jetson"].son.toString()
</pre>

https://en.wikibooks.org/wiki/Reverse_Engineering/Mac_OS_X

https://davidwalsh.name/reverse-engineer-os-ios-software

https://www.bennadel.com/blog/2923-decoupling-component-and-layout-responsibilities-in-reactjs.htm

== Decoupling Code and Configuration (INI, CFG, HTACCESS)

https://news.ycombinator.com/item?id=19653834

https://arp242.net/json-config.html

https://www.xkyle.com/Configuration-as-Code-Is-It-That-Good-of-an-Idea/