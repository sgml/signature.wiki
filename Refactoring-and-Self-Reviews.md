>I realized that while it is great to take pride in your work, you should not attach your sense of self into your work. This is often because once you attach a sense of self or personal attachment into your work, it can become harder to accept criticism of your work and strive to iterate or improve on it.

## Reasons for Refactoring Encoded into IDEs

| Encoded Reason        | How IDEs Implement It                          | Example Refactor                  |
|-----------------------|-----------------------------------------------|-----------------------------------|
| Rename consistency    | IDEs ensure renaming updates all references safely | Rename Method → changes method name across the project |
| Encapsulation enforcement | IDEs encourage hiding implementation details and exposing cleaner APIs | Encapsulate Field → generates getters/setters automatically |
| Code reuse & modularity | IDEs help extract repeated logic into reusable methods or classes | Extract Method/Class → pulls out duplicated code |
| Simplify signatures   | IDEs streamline method parameters for clarity and maintainability | Change Method Signature → adds/removes/reorders parameters safely |
| Safe deletion         | IDEs prevent accidental removal of code still in use | Safe Delete → checks references before deleting |
| Improve readability   | IDEs restructure code to make intent clearer | Inline Variable/Method → replaces temporary variables with direct expressions |
| Package organization  | IDEs help reorganize classes into logical packages | Move/Repackage → shifts classes without breaking imports |
| Bug prevention        | IDEs automate fixes that reduce common coding errors | Introduce Parameter Object → prevents mismatched arguments |
| Fix null handling     | IDEs provide tools to reduce null pointer exceptions | Replace Temp with Query → avoids unsafe temporary variables |
| Eliminate logic errors | IDEs highlight and refactor fragile conditional code | Extract Conditional → separates complex logic into safer methods |


Remove dependencies on the variable which caused the bug (questionId === ???)

Replace the conditional logic with a hashed array tree of all states (https://en.wikipedia.org/wiki/File:HashedArrayTree16.svg)

Use that array to generate other arrays of actions (function calls) and metadata (HTML/CSS)

Reference those in templates rather than using conditional logic

Limit code to declarative and interrogative array methods:

* declarative
 * from
 * keys
 * map
 * reduce
 * filter

* imperative
 * some
 * indexOf
 * every

## References

* https://github.com/facebook/jest/pull/3668

* https://github.com/facebook/jest/issues/4362

* http://www.saxonica.com/papers/xmlprague-2019mhk.pdf