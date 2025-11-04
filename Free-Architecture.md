## C4 Model Flow Diagram
* https://www.ibm.com/garage/method/practices/code/c4-model-for-software-architecture/
* https://www.diagrams.net/blog/c4-modelling
* https://www.programmersought.com/article/46825315561/

## Gang of Four
### Observer + Interceptor Flow Diagram
```
                          +---------------------+
                          |      Publisher      |
                          |     (Subject)       |
                          +---------------------+
                                     |
                                     |  notify(event)
                                     v
                          +---------------------+
                          |     Interceptor     |
                          | (InterceptingFilter)|
                          +---------------------+
                                     |
                                     |  forward(event)
                                     v
                          +---------------------+
                          |      Subscriber     |
                          |      (Observer)     |
                          +---------------------+

Legend:
- Observer Pattern: Publisher → Subscriber
- Interceptor Pattern: Interceptor inserted between Publisher and Subscriber
- Interceptor can:
    • Inspect or modify the event
    • Block or short-circuit the dispatch
    • Log, transform, or enrich the message
```

### Observer + Interceptor Venn Diagram

```
          +--------------------+
          |     Observer       |
          |  (reacts to event) |
          +--------------------+
                   /\
                  /  \
                 /    \
                /      \
               /        \
              /          \
             /            \
            /              \
           /                \
+--------------------+     +----------------------+
|   Interceptor      |<--->|   Shared Concerns    |
| (filters event)    |     |  - Message awareness |
+--------------------+     |  - Decoupled wiring  |
                           |  - Cross-cutting     |
                           |    behavior          |
                           +----------------------+
```

## TLD
* http://napzo.com/create-free-website/
* http://genrontech.com/top-10-free-domain-name-registration-website/
* http://www.gnutomorrow.com/review-best-free-top-level-domain-tld-name-providers/
* https://en.wikipedia.org/wiki/List_of_Internet_top-level_domains

## Community Building
* https://distributed.blog/2019/07/02/on-building-automattic/


## Information Architecture
* https://alistapart.com/article/no-more-faqs-create-purposeful-information-for-a-more-effective-user-experi/
* https://help.archive.org/hc/en-us/articles/360018818271-Internet-Archive-Metadata
* https://en.wikipedia.org/wiki/Zachman_Framework

## Horizontal Scaling
* https://www.ncbi.nlm.nih.gov/books/NBK350677/
* https://apps.dtic.mil/sti/pdfs/AD1123285.pdf
* https://apps.dtic.mil/sti/pdfs/AD1087333.pdf
* https://apps.dtic.mil/sti/pdfs/AD1081014.pdf
* https://software.af.mil/wp-content/uploads/2019/12/DoD-Enterprise-DevSecOps-Initiative-Keynote-v1.7.pdf
* https://apps.dtic.mil/sti/pdfs/AD1000434.pdf


## Non-commercial
* https://freemusicarchive.org/License_Guide
* https://www.ncbi.nlm.nih.gov/pmc/tools/openftlist/
* http://openaccess.eprints.org/index.php?/archives/1155-In-Defence-of-Elsevier.html
* https://www.ted.com/about/our-organization/our-policies-terms/ted-talks-usage-policy

## Commercial
* https://archive.org/details/CcMusicForCommercialUse
