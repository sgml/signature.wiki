1. Search for github.io pages. For example: +gallery site:github.io
2. Copy a github.io repo
3. Enable the Github pages tool in the settings of the cloned repo
4. Inspect the page to find libraries, DOM IDs and API requests
5. Customize the page using the keyboard shortcuts of the browser and the W3C Validator
5. Use wikimedia commons for placeholder images. For example: homes site:commons.wikimedia.org
6. Use wikimedia commons for SVG letters to splice into logos. For example: svg "letter w" site:commons.wikimedia.org
7. Use bootstrap components for rapid prototyping

## Deduplication
```
#!/bin/sh

# The input string
echo "aaa bbb ccc aaa bbb aaa" | 

# Replace multiple occurrences of 'aaa' with a single 'aaa'
sed ':start; s/\(aaa \)\1/\1/; t start'
```

## Pattern Matching
```
downsides:
  - Complexity: Implementing pattern matching can be complex, especially for intricate patterns and large datasets. This can lead to increased development time and potential for errors.
  - Performance: Pattern matching can be resource-intensive, particularly when dealing with large volumes of data. This can slow down system performance if not optimized properly.
  - Maintenance: Keeping pattern matching rules up-to-date can be challenging, especially as new patterns and threats emerge. Regular updates and maintenance are required to ensure effectiveness.
  - False Positives/Negatives: There is always a risk of false positives (incorrectly identifying something as a match) and false negatives (failing to identify a true match), which can impact the accuracy of the system.

security_risks:
  - Evasion Techniques: Attackers can use various techniques to evade pattern matching, such as obfuscating code or using polymorphic malware that changes its appearance to avoid detection.
  - Signature Database Limitations: Pattern matching relies on a database of known signatures. If a new or unknown threat doesn't match any existing signatures, it can go undetected.
  - Resource Exhaustion: Attackers can exploit pattern matching by creating patterns that cause excessive resource consumption, leading to denial-of-service (DoS) attacks.
  - Data Exposure: If pattern matching is used to process sensitive data, there is a risk of exposing this data if the system is compromised.
```

## Google Docs and Sheets RegExp
* UUID4 search and replace ending with @example.org domain name
<pre>
Find: ([a-z0-9]{8}-[^@]+)
Replace: $1@example.org
</pre>
## Regex Utils
### SVG encoding

           ('<text x="0" y="0" alignment-baseline="middle" font-size="12" stroke-width="0" stroke="black" text-anchor="middle">HueLink</text>').replace(/</g,'%3C').replace(/"/g,"'").replace(/>/g,'%3E')

## References

* https://www.sitepoint.com/expressions-javascript/

* https://rosettacode.org/wiki/Word_wrap

* https://www.tutorialspoint.com/javaregex/javaregex_characters.htm

* https://shred.zone/cilla/page/380/little-java-regex-cookbook.html

* https://www.rafaybaloch.com/2017/06/bad-meets-evil-php-meets-regular.html

* https://docs.microsoft.com/en-us/dotnet/standard/base-types/character-escapes-in-regular-expressions

* https://www.perl.com/pub/2004/01/16/regexps.html/
 
* https://medium.freecodecamp.org/client-side-web-scraping-with-javascript-using-jquery-and-regex-5b57a271cb86

* http://nshipster.com/nsregularexpression/

* https://foundation.zurb.com/sites/docs/forms.html

* https://www.juptr.io/juptrblogs/_e67b0d1e-98f8-44fb-b431-845005f36129.html

* http://www.rexegg.com/regex-modifiers.html

* https://www.tutorialspoint.com/csharp/csharp_regular_expressions.htm

* https://www.tutorialspoint.com/java/java_regular_expressions.htm