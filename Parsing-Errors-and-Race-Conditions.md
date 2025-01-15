Non-preemptive multitasking means that when two function calls have the same priority, one call needs to return a dynamic proxy that if accessed, blocks until the value returns

Shared nothing multitasking means that processes are isolated from one another, share no mutable state, and a failure in one process cannot affect another process in an unstructured way.

* https://github.com/TheHackerDev/race-the-web
* https://www.owasp.org/index.php/Reviewing_Code_for_Race_Conditions
* http://onsmalltalk.com/smalltalk-concurrency-playing-with-futures
* http://pillarhub.pharocloud.com/hub/Uko/concurrentProgrammingInPharo
* https://www.eiffel.org/doc/solutions/Concurrent%20programming%20with%20SCOOP
* https://www.w3.org/XML/Processing/
* http://www.devx.com/xml/Article/38037/0/page/2
* http://tests.xproc.org
* https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/04-Testing_for_HTTP_Parameter_Pollution

## Parsers
### URL Parser
```
URL ::= Scheme ":" [ "//" Authority ] [ "/" Path ] [ "?" Query ] [ "#" Fragment ]

Scheme ::= "http" | "https" | "ftp" | "file" | ...

Authority ::= [ Userinfo "@" ] Host [ ":" Port ]

Userinfo ::= User [ ":" Password ]

Host ::= hostname | IPv4address | IPv6address

Path ::= path-segment [ "/" path-segment ]...

Query ::= [ "?" query-part [ "&" query-part ]... ]

Fragment ::= "#" fragment

path-segment ::= *pchar

query-part ::= key "=" value

pchar ::= unreserved | pct-encoded | sub-delims | ":" | "@"

unreserved ::= ALPHA | DIGIT | "-" | "." | "_" | "~"

sub-delims ::= "!" | "$" | "&" | "'" | "(" | ")" | "*" | "+" | "," | ";" | "="

fragment ::= *pchar
```
