## Definitions
CQRS means that your read and write models become separate. Instead of interacting directly with the underlying datamodel, you will collect mutations on content using Event Sourcing (ES). This means that the events are collected very fast.

## Portable Data
### JSON
- **mod_cjson**: This module provides REST/JSON services in C using the cJSON framework. It allows for encoding and decoding JSON data. [Learn more about mod_cjson](https://github.com/DaveGamble/cJSON)
- **Apache Johnzon**: This project provides an implementation of the JSON-P (JSR-353) and JSON-B (JSR-367) specifications. It includes modules for JSON processing, object mapping, and WebSocket integration. [Learn more about Apache Johnzon](https://johnzon.apache.org/)

### Atom
- **mod_atom**: This module implements the server side of the Atom Publishing Protocol as an Apache module. It allows for creating and consuming Atom documents and supports AtomPub servers. [Learn more about mod_atom](https://github.com/rswarthout/mod_atom)

### WebDAV
- **mod_dav**: This module provides WebDAV (Web-based Distributed Authoring and Versioning) functionality for Apache. It allows for creating, moving, copying, and deleting resources and collections on a remote web server. [Learn more about mod_dav](https://httpd.apache.org/docs/2.4/mod/mod_dav.html)

## HTTPD/Symfony/Rails/Laravel/Django/Flask

| **Apache HTTPD Module**¹ | **Ruby on Rails Equivalent**² | **Drupal Equivalent**³ | **Django Equivalent**⁴ | **Spring MVC Equivalent**⁵ |
|--------------------------|------------------------------|------------------------|-----------------------|----------------------------|
| **mod_rewrite**¹         | **rack-rewrite**²            | [**Redirect module**³](https://www.drupal.org/project/redirect) | **django-urls**⁴      | **spring-webmvc**⁵         |
| **mod_php**              | **Passenger**                | PHP is used for backend processing | **Django with WSGI**  | **Spring with Servlets**   |
| **mod_headers**          | **rack-headers**             | [**Drupal Header module**](https://www.drupal.org/project/header) | **django-headers**    | **spring-webmvc**          |
| **mod_security**         | **rack-security**            | Drupal uses .htaccess for security | **django-security**   | **spring-security**        |
| **mod_proxy**            | **rack-proxy**               | N/A                   | **django-proxy**      | **spring-proxy**           |
| **mod_filter**           | **rack-filter**              | [**Drupal Filter module**](https://www.drupal.org/project/form_filter_fields) | **django-filter**     | **spring-filter**          |
| **mod_cache**            | **rack-cache**               | [**Drupal Cache API**](https://www.drupal.org/docs/8/api/cache-api/cache-api-overview) | **django-cache**      | **spring-cache**           |
| **mod_dav**              | **N/A**                      | [**Drupal WebDAV module**](https://www.drupal.org/project/webdav) | **django-dav**        | **N/A**                    |
| **mod_env**              | **rack-env**                 | [**Drupal Environment Indicator**](https://www.drupal.org/project/environment_indicator) | **django-environ**    | **spring-env**             |
| **mod_file_cache**       | **N/A**                      | [**Drupal Cache API**](https://www.drupal.org/docs/8/api/cache-api/cache-api-overview) | **django-file-cache** | **N/A**                    |
| **mod_info**             | **N/A**                      | N/A                   | **django-info**       | **spring-info**            |
| **mod_heartbeat**        | **N/A**                      | N/A                   | **django-heartbeat**  | **spring-heartbeat**       |
| **mod_so**               | **N/A**                      | N/A                   | **django-so**         | **spring-so**              |
| **mod_status**           | **N/A**                      | N/A                   | **django-status**     | **spring-status**          |
| **mod_wsgi**             | **Phusion Passenger**        | N/A                   | **django-wsgi**       | **spring-wsgi**            |


### Web Search Automation
#### Perl -> Java -> OCaml

## Framework Migration Table: From WWW::Mechanize → Nutch → Ocamlnet

| Dimension                        | WWW::Mechanize (Perl)                                                                 | Nutch (Java)                                                                 | Ocamlnet (OCaml)                                                                 |
|----------------------------------|----------------------------------------------------------------------------------------|------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| **Era**                          | Early 2000s                                                                            | Mid 2000s–2010s                                                              | 2010s–present                                                                    |
| **Philosophy**                   | Agent-based automation, HTML traversal                                                 | Web-scale crawling + indexing                                                | Typed, compositional, semantic filtering                                         |
| **Search Metaphor**              | Traversal as mimicry — simulating user behavior                                        | Crawling as ingestion — absorbing the web                                   | Traversal as epistemic filtering — refining symbolic knowledge                   |
| **Indexing Model**               | None native; relies on external parsing                                                | Built-in inverted index via Lucene core                                      | Custom indexing via typed modules or external stores                             |
| **Query Language**               | Not applicable; navigation-focused                                                     | Lucene-style query syntax                                                    | Functional predicates and filter chains                                          |
| **Deployment Context**           | Local scripts, scraping agents                                                         | Distributed crawling clusters                                                | Embedded systems, semantic web, static analysis                                  |
| **Extensibility**                | CPAN modules, regex, form automation                                                   | Plugin architecture, Hadoop integration                                      | Functor-based composition, module overlays                                       |
| **Tradeoffs**                    | High control, low abstraction                                                          | High scale, moderate complexity                                              | High precision, steep learning curve                                              |
| **Symbolic Overlay**             | Search as agent mimicry — the scout navigating terrain                                 | Search as web digestion — the harvester consuming content                    | Search as semantic traversal — the curator filtering meaning                     |
| **RSS Interop**                  | Full support via `XML::RSS`, `Feed::Find`; feeds treated as pollable terrain           | Limited support; feeds crawled as static content                             | Strong support via `Netrss`, `Netchannel`; feeds treated as typed streams        |
| **AtomPub Support**              | Partial support via `XML::Atom`; not idiomatic                                         | Not native; Atom feeds treated as crawlable documents                        | Full support via `Netatom`; publishing and feed parsing as first-class features  |
| **WebDAV Support**               | Not supported natively; requires external modules                                      | Not supported                                                                | Full support via `Netwebdav`; typed resource manipulation                        |
| **RSS Enclosures (Podcasting)**  | Manual extraction of `<enclosure>` tags; used in scripted podcast polling              | Enclosures crawled but not semantically parsed                               | Typed support via `Netrss`; enclosures treated as streamable media resources     |
| **Known CVEs**                   | Minor CVEs over time; mostly HTML parsing and unsafe redirects                         | Multiple CVEs including remote code execution and path traversal             | Very few public CVEs; low exposure but limited visibility in mainstream databases|
| **Latest Release Date**          | March 2025 — version 2.05                                                              | July 20, 2025 — version 1.21                                                 | January 8, 2025 — part of OCaml 5.3 ecosystem                                    |


### Rails Middleware for XSLT
#### Implementation
```
# lib/middleware/xslt_renderer.rb
class XsltRenderer
  def initialize(app)
    @app = app
  end

  def call(env)
    status, headers, response = @app.call(env)

    if headers['Content-Type'] == 'application/xml'
      xslt = Nokogiri::XSLT(File.read('path/to/your_stylesheet.xsl'))
      xml = Nokogiri::XML(response.body)
      
      # Check and get the version of the XSLT processor
      xslt_processor_version = xslt.doc.xpath('/xsl:stylesheet/@version', 'xsl' => 'http://www.w3.org/1999/XSL/Transform').text

      # Set the version as a parameter
      transformed_response = xslt.transform(xml, 'xslt_processor_version' => xslt_processor_version).to_s

      Rails.logger.info "XSLT Processor Version: #{xslt_processor_version}"

      headers['Content-Length'] = transformed_response.bytesize.to_s
      [status, headers, [transformed_response]]
    else
      [status, headers, response]
    end
  end
end
```
#### Config
```
# config/application.rb
config.middleware.use "XsltRenderer"
```
#### Custom Model
```
# app/models/book.rb
class Book < ApplicationRecord
  def to_xml(options = {})
    Nokogiri::XML::Builder.new do |xml|
      xml.book {
        xml.title title
        xml.author author
        xml.published_at published_at
      }
    end.to_xml
  end
end
```
#### Data Model
```
# app/models/book.rb
class Book < ApplicationRecord
  def to_xml(options = {})
    Nokogiri::XML::Builder.new do |xml|
      xml.book {
        xml.title title
        xml.author author
        xml.published_at published_at
      }
    end.to_xml
  end
end
```
#### Output
```
<!-- path/to/your_stylesheet.xsl -->
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:param name="xslt_processor_version"/>
  <xsl:template match="/">
    <html>
      <body>
        <h1>XSLT Processor Version: <xsl:value-of select="$xslt_processor_version"/></h1>
        <!-- Add other transformation logic here -->
      </body>
    </html>
  </xsl:template>
</xsl:stylesheet>
```

### Caching
* https://guides.rubyonrails.org/v8.0/autoloading_and_reloading_constants.html

### References
* https://rubygarage.org/blog/ruby-on-rails-and-symfony-comparison
* https://steelkiwi.com/blog/ruby-django-laravel-frameworks-comparison/
* https://blog.arkency.com/2017/05/whats-inside-the-rails-ddd-workshop-application/
* https://blog.arkency.com/2015/07/testing-event-sourced-application/
* https://www.thedigitalcatonline.com/blog/2016/11/14/clean-architectures-in-python-a-step-by-step-example/

## CQRS
* http://www.bizcoder.com/for-xml-path-and-cqrs
* https://phil.tech/2018/05/21/picking-an-api-paradigm-implementation/
* https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs

## gRPC
* https://docs.microsoft.com/en-us/archive/msdn-magazine/authors/dino_esposito

## XMPP
* https://planet.jabber.org/
* http://blog.fanout.io/2013/10/09/publishing-json-over-xmpp/

## ESB
* https://blogs.mulesoft.com/tag/esb/

## XQuery
* https://dzone.com/articles/five-tips-for-simplifying-semantic-namespaces

## GraphQL
* https://no-kill-switch.ghost.io/graphql-is-awesome-you-should-probably-not-use-it/

## HTML DOM
### DOM APIs Without Direct Equivalents in React, Vue, Angular, or AngularJS

| DOM API | URL |
|--------------------------|---------------------------------------------------------------------|
| `document.createDocumentFragment()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Document/createDocumentFragment) |
| `document.createEvent()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Document/createEvent) |
| `window.requestAnimationFrame()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame) |
| `Element.classList.add()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList) |
| `Element.insertAdjacentHTML()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/insertAdjacentHTML) |
| `Element.matches()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches) |
| `Element.closest()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/closest) |
| `Element.contains()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/contains) |
| `Element.getBoundingClientRect()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect) |
| `Element.scrollIntoView()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView) |
| `navigator.sendBeacon()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon) |
| `Touch.identifier` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Touch/identifier) |
| `URL.createObjectURL()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL) |
| `URLSearchParams.append()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/append) |
| `URLSearchParams.delete()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/delete) |
| `URLSearchParams.get()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/get) |
| `URLSearchParams.getAll()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/getAll) |
| `URLSearchParams.has()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/has) |
| `URLSearchParams.set()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/set) |
| `URLSearchParams.sort()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/sort) |
| `document.styleSheets` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Document/styleSheets) |
| `screen.width` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Screen/width) |
| `Event.preventDefault()` | [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault) |
