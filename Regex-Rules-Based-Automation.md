## How to Replace a String while honoring Escape Characters in JavaScript
<pre>
function replacer(match, offset, fullstring)
  {
  return match.substr(-1);
  }

function mapper(match, offset, fullstring)
  {
  return offset;
  }

// replace ## with the index; replace \\# with #
"####\\##\\#".replace(/#(?=#|$)/g, mapper).replace(/\\./g, replacer); //012#5#8
</pre>

## UUID Regex

* Find: `([a-z0-9-]{36})`
* Replace: `""`

## References
* https://www.hackerearth.com/practice/machine-learning/advanced-techniques/regular-expressions-string-manipulation-r/tutorial/
* https://blog.ouseful.info/2013/05/22/notes-on-narrative-science-and-automated-insight/
* https://datascience.stackexchange.com/questions/26789/should-i-use-regex-or-machine-learning
* https://www.hackerearth.com/practice/machine-learning/advanced-techniques/regular-expressions-string-manipulation-r/tutorial/
* https://news.ycombinator.com/item?id=12269468
* https://ai.stackexchange.com/questions/5577/is-it-possible-to-write-an-adaptive-parser
* https://www.import.io/post/neural-nets-how-regular-expressions-brought-about-deep-learning/
* https://ai.stackexchange.com/questions/7794/how-can-i-detect-datetime-patterns-in-text
