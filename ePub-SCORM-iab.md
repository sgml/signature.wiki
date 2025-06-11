## Editors

There is the Sigil ePub editor, the ePub edition of the BlueGriffon editor, and a few debugging tools which will help:

 * [Sigil Editor](https://github.com/Sigil-Ebook/Sigil)
 * [BlueGriffon ePub edition](http://www.bluegriffon-epubedition.com/)
 * [ePubCheck](https://github.com/IDPF/epubcheck)
 * [App-XML-DocBook-Builder](http://search.cpan.org/dist/App-XML-DocBook-Builder/)
 * [DocBook stylesheets for ePub3 output](http://sourceforge.net/projects/docbook/files/epub3/)
 * [ASCIIDOC](http://asciidoc.org/)
 * [NLM-to-ePub3 File Conversion](https://www.ncbi.nlm.nih.gov/books/NBK159966/)

## Comparison
| Format  | MIME Type | Specification URL | GitHub Topic | Subreddit |
|---------|--------------|----------------------------------------------------|-------------------|--------------|
| **PDF** | `application/pdf` | [ISO 32000](https://www.iso.org/standard/75839.html) | [pdf](https://github.com/topics/pdf) | [r/PDF](https://www.reddit.com/r/PDF/) |
| **Gemtext** | `text/gemini` | [Gemini Protocol Spec](https://gemini.circumlunar.space/docs/specification.html) | [gemini-protocol](https://github.com/topics/gemini-protocol) | [r/GeminiProtocol](https://www.reddit.com/r/GeminiProtocol/) |
| **RTF** | `application/rtf` | [RTF Spec](https://www.microsoft.com/en-us/download/details.aspx?id=10725) | [rtf](https://github.com/topics/rtf) | *(No dedicated subreddit found)* |
| **ODT** | `application/vnd.oasis.opendocument.text` | [OASIS OpenDocument Spec](https://www.oasis-open.org/standards/odf/) | [opendocument](https://github.com/topics/opendocument) | [r/OpenDocument](https://www.reddit.com/r/OpenDocument/) |
| **EPUB** | `application/epub+zip` | [EPUB Spec](https://www.w3.org/TR/epub/) | [epub](https://github.com/topics/epub) | [r/EPUB](https://www.reddit.com/r/EPUB/) |

## Converters
```
mit_licensed_tools:
  - name: markdown-to-ebook
    function: Converts Markdown to EPUB, MOBI, and PDF with structured formatting.
    license_url: https://github.com/k2052/markdown-to-ebook
  - name: ebook-convert (Calibre CLI)
    function: Converts MOBI and EPUB to EPUB3 with metadata optimization.
    license_url: https://github.com/kovidgoyal/calibre
  - name: mdBook
    function: Generates EPUB3 from Markdown with navigation support.
    license_url: https://github.com/rust-lang/mdBook

ai_enhancements:
  - automated_formatting: AI refines Markdown structure for EPUB3 compatibility.
  - metadata_optimization: AI extracts and enhances metadata for better indexing.
  - accessibility_improvements: AI generates alt-text for images and optimizes navigation.
  - error_correction: AI ensures valid EPUB3 structure and fixes inconsistencies.
```

## Tutorials

 * [Hoopla Digital: Electronic Publishing Genre](https://www.hoopladigital.com/genre/917231521?kindId=5)
 * [Build a digital book with ePub](http://www.ibm.com/developerworks/xml/tutorials/x-epubtut/)
 * [Create rich-layout publications in ePub3 with HTML5, CSS3, and MathML](http://www.ibm.com/developerworks/web/library/x-richlayoutepub/index.html)
 * [Polish the ePub](http://www.ibm.com/developerworks/opensource/library/x-polishepubs/index.html)
 * [How to Make a Kindle eBook from Scratch with HTML, XML and CSS | Alicia Ramirez](https://www.aliciaramirez.com/2014/05/how-to-make-a-kindle-ebook-from-scratch/)

## ePub Generation Tools
* https://www.xml.com/news/2018-08-xmlmind-ebook-compiler-v13/
* https://www.adobe.com/uk/acrobat/resources/document-files/ebook-files/mobi.html
* https://teipublisher.com/exist/apps/tei-publisher-home/index.html
* https://tei-c.org/release/xml/tei/stylesheet/epub3/tei-to-epub3.xsl

## ePub Specifications
* http://www.idpf.org/epub/linking/cfi/epub-cfi.html

## SCORM
* https://muhe.ca/blogs/genai-scorm-composer/
* https://www.elearninglearning.com/flash-to-html5-conversion/scorm/
* https://community.articulate.com/discussions/building-better-courses/reverse-engineering-scorm-packages-for-editing
* https://scorm.com/scorm-explained/technical-scorm/

## TinCan / xAPI / Rustici
* https://xapi.com/share-statements-between-courses/
* https://developer.thoughtindustries.com/graphql/

## iab
* https://iabtechlab.com/ads-txt/
* http://www.adotas.com/2016/02/vast-4-0-what-does-iabs-recent-video-ad-serving-template-mean-for-publishers-and-advertisers/
* https://developers.google.com/interactive-media-ads/

## Flash/HTML5
* https://www.elearninglearning.com/2020/flash-to-html5-conversion/

## PhoneGap

* https://cordova.apache.org/docs/en/latest/guide/appdev/security/