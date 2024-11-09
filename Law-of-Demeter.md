* Functions all take the same set of arguments
* Each template is a standalone document
* No string literals or global variables in functions
* Methods and arguments are passed via templates

Example:
* Template API converts arguments into instances

Instead of:
<pre>
function foo(){
var injector = angular.injector(['ng', 'myModule']);
var greeter = injector.get('greeter');
}
</pre>
do:
<pre>
<foo class="angular" method="injector" arg="bar" cb="baz,bop">
</pre>
with:
function foo(){
var modules = ['ng', 'myModule'];
console.log(foo.class);
}

and `isolateScope` and `bindToController` set to true by default.

**References**
* http://www.xmlplease.com/xml/pi/
* https://help.adobe.com/livedocs/coldfusion/7/htmldocs/wwhelp/wwhimpl/common/html/wwhelp.htm?context=ColdFusion_Documentation&file=00000998.htm
* https://wiki.oasis-open.org/uiml/Practical_use_of_templates
* https://stackoverflow.com/questions/8222757/assign-property-reference-in-javascript/22112086#22112086
* https://medium.com/@evan.hopkins.us/the-law-of-demeter-and-its-application-to-react-ab1e054f13c5
* https://www.oxysuisse.ch/files/public/docs/20010100-lee-cy-glantz-sa-tobacco-industry-in-switzerland.pdf
* file:///home/think/Downloads/Mount_uchicago_0330D_14366.pdf