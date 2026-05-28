## C4 Model Flow Diagram
* https://www.ibm.com/garage/method/practices/code/c4-model-for-software-architecture/
* https://www.diagrams.net/blog/c4-modelling
* https://www.programmersought.com/article/46825315561/

## Multiplexing
```
user_story:
  title: "Multiplexed Customer-Specific Modernization Framework in Emacs"
  as_a: "platform engineer"
  i_want: "a modernization framework implemented entirely in Emacs with a stable core major mode, customer-specific minor modes, and multiplexed buffer-level execution contexts"
  so_that: "I can tune behavior per customer without duplicating code while keeping the system extensible, scalable, and regression-safe"

functional_requirements:
  core_major_mode:
    - "Provide shared modernization logic"
    - "Expose hooks for pre-scan, post-scan, and transformation phases"
    - "Maintain stable public APIs"
  customer_specific_minor_modes:
    - "Define buffer-local variables"
    - "Encode environment constraints"
    - "Provide advice wrappers for restricted environments"
    - "Must not modify the core major mode"
  multiplexing:
    - "Support multiple customer contexts running simultaneously in separate buffers"
    - "Each buffer maintains its own active minor modes and local variables"
    - "Switching buffers switches customer context automatically"
  extensibility:
    - "New customers can be added without modifying existing code"
    - "All extension points must use hooks or advice"

definition_of_done:
  core_implementation:
    - "modernization-mode implemented as a derived major mode"
    - "Customer-specific minor modes implemented with buffer-local configuration"
    - "Multiplexing validated with at least two concurrent customer buffers"
  documentation:
    - "Inline docstrings for all public functions and variables"
    - "README describing how to create a new customer minor mode"
    - "Example configuration demonstrating multiplexed buffers"
  regression_testing:
    framework: "ERT (Emacs Lisp Regression Testing)"
    requirements:
      - "Automated tests cover major mode initialization"
      - "Tests validate minor mode activation/deactivation"
      - "Tests confirm buffer-local variable isolation"
      - "Tests validate multiplexing behavior across buffers"
      - "Tests confirm hook execution ordering"
      - "Tests validate advice wrapping behavior"
    batch_command: |
      emacs -Q --batch -l ert -l tests.el -f ert-run-tests-batch-and-exit
  quality_gates:
    - "No byte-compiler warnings"
    - "All public APIs marked stable"
    - "All tests green"
    - "Adding a new customer minor mode requires zero changes to the core major mode"
```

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
