>The fact is that when node.js came along, JavaScript replaced Java and C#, but this led to things like classes in ES6, dependency injection in Angular.js, decorators in Ember, CSS-in-JS, ecosystem lock-in, engine-lock-in, etc, etc.

## Simplicity
1. Parent CSS Model
2. HTML Document
3. IFrame Process
4. Blockquote Viewport
5. Local CSS Model
6. Hyperlink Navigation
7. Mailto Communication

### Dark Mode
```
+------------------------------------------------------------------------------+
|                           PARENT CSS MODEL                                  |
|------------------------------------------------------------------------------|
| dark mode                                                                    |
| typography                                                                   |
| density                                                                       |
| color policy                                                                  |
|                                                                              |
| affects every iframe                                                         |
+------------------------------------------------------------------------------+
                                   |
                                   v

+------------------------------------------------------------------------------+
|                            HTML DOCUMENT                                    |
+------------------------------------------------------------------------------+
                                   |
                +------------------+------------------+
                |                  |                  |
                v                  v                  v

       +---------------+  +---------------+  +---------------+
       | IFRAME        |  | IFRAME        |  | IFRAME        |
       | Navigation    |  | Workspace     |  | Inspector     |
       +---------------+  +---------------+  +---------------+
                |                  |                  |
                v                  v                  v

       +---------------+  +---------------+  +---------------+
       | BLOCKQUOTE    |  | BLOCKQUOTE    |  | BLOCKQUOTE    |
       | Context View  |  | Document View |  | Detail View   |
       +---------------+  +---------------+  +---------------+
                |                  |                  |
                v                  v                  v

       +---------------+  +---------------+  +---------------+
       | LOCAL CSS     |  | LOCAL CSS     |  | LOCAL CSS     |
       | Nav Model     |  | Work Model    |  | Detail Model  |
       +---------------+  +---------------+  +---------------+

                \                  |                  /
                 \                 |                 /
                  \                |                /
                   +---------------+---------------+
                                   |
                                   v

                         +-------------------+
                         | HYPERLINKS        |
                         |-------------------|
                         | document changes  |
                         | viewport changes  |
                         | process changes   |
                         +-------------------+

                                   |
                                   v

                         +-------------------+
                         | MAILTO FAQ        |
                         |-------------------|
                         | opens new window  |
                         | launches mail     |
                         | human support     |
                         +-------------------+
```

## Adapter of Adapters

Source: https://c2.com/cgi/fullSearch?search=adapter

### 1. All seven are literally the Adapter / Wrapper pattern

Each wraps an existing capability so a second, otherwise-incompatible implementation can stand in behind
the same calling convention. That's the definition of an adapter — and the c2 advice "adapt, don't
(re)implement" is exactly the stance every plan takes (reuse the seam, don't rewrite the callers).

- <https://wiki.c2.com/?AdapterPattern>
- <https://wiki.c2.com/?WrapperPattern>
- <https://wiki.c2.com/?AdaptDontImplement>

### 2. The real unifying frame: Ports and Adapters (Hexagonal)

Collectively the seven are a Ports-and-Adapters architecture: the app core (clients, models, task logic,
the Flask app) stays fixed behind a port, and interchangeable adapters plug in on the outside
(requests/curl, DB engines, log sinks, runners, toolchains). This is the single best name for what the set
is doing.

- <https://wiki.c2.com/?PortsAndAdaptersArchitecture>
- <https://wiki.c2.com/?HexagonalArchitecture>

### 3. One stable interface, multiple interchangeable bodies

Every plan splits a stable handle (a `Protocol`, a `logging.Handler`, a dispatcher contract) from >=2
swappable implementations — the Bridge / Handle-Body / Pluggable-Adaptor shape: vary the implementation
without disturbing the abstraction.

- <https://wiki.c2.com/?BridgePattern>
- <https://wiki.c2.com/?HandleBodyPattern>
- <https://wiki.c2.com/?PluggableAdaptor>

### 4. Program to an interface defined independently of any implementation

Selection happens at one binding/factory/seam; callers depend on the abstraction, never the concrete
backend. The c2 canon: define the interface independent of, and before, the classes that satisfy it.

- <https://wiki.c2.com/?InterfacesIndependentOfImplementation>
- <https://wiki.c2.com/?WriteInterfacesBeforeClasses>
- <https://wiki.c2.com/?AbstractionFromInterface>

### 5. Add a backend by retrofitting/extending, not rewriting

In each plan the new backend arrives as a *new* implementation retrofitted onto an existing seam; the
existing classes (vendor clients, task files, models, the app factory) are left untouched — open for
extension.

- <https://wiki.c2.com/?RetrofitInterfacePattern>
- <https://wiki.c2.com/?ExtendToImplementInterfaces>
- <https://wiki.c2.com/?FlexibleAndExtensible>

### 6. The adapter is one well-bounded seam (modularity / micro-architecture)

The swap concern is isolated from business logic — a thin stable middle layer through which everything
routes. Each plan insists the branching live in exactly that one place.

- <https://wiki.c2.com/?WhatIsModularity>
- <https://wiki.c2.com/?MicroArchitecture>
- <https://wiki.c2.com/?StableMiddleMan>

### 7. Every plan admits the abstraction is leaky / best-effort

None claims perfect equivalence: SQLite can't do plpgsql, curl can't pool connections, OPML isn't a
stream, Flask isn't Lambda, moto isn't AWS, 3.10 != 3.12. Each ships an explicit escape hatch
(requires_postgres, requires_requests, HTTP-only, --allow-aws). c2 names this honestly: you can't
abstract much past the interface, abstractions get bypassed, and the result can be flimsy if you pretend
otherwise.

- <https://wiki.c2.com/?CantAbstractMuchPastInterfaces>
- <https://wiki.c2.com/?BypassableAbstraction>
- <https://wiki.c2.com/?FlimsyAndBarelyFunctional>

### 8. The payoff is testability — substitute a fake/cheap backend for the real one

A recurring justification is "now you can run against a cheap or fake backend": SQLite for Postgres, moto
for AWS, a stub server for HTTP, modulino for a Lambda — i.e. substitute a class/double to test what the
object does.

- <https://wiki.c2.com/?SubstituteClass>
- <https://wiki.c2.com/?HowToTestCallsMadeByAnObject>
- <https://wiki.c2.com/?UnitTestsAndDatabases>

### 9. The "adapter zoo" — proof the shape recurs across domains

c2's adapter search is full of the *same* shape specialized per domain, which is exactly what the seven
plans are (each adapts a different boundary). A sampler that maps onto our set:

- <https://wiki.c2.com/?MessageAdapter>, <https://wiki.c2.com/?TwoWayAdapter> ~ requests<->curl
- <https://wiki.c2.com/?TeeAdapter>, <https://wiki.c2.com/?MuxAdapter>, <https://wiki.c2.com/?DemuxAdapter> ~ a log sink fan-out
- <https://wiki.c2.com/?ShieldAdapter>, <https://wiki.c2.com/?ExceptionAdapter> ~ fail-open guards / error mapping
- <https://wiki.c2.com/?CompressAdapter>, <https://wiki.c2.com/?AsyncAdapter>, <https://wiki.c2.com/?LockAdapter>, <https://wiki.c2.com/?AdapterPipeline>

### Honest meta-denominator: several are contrived / speculative

A few adapters invent an interface purely to enable a switch the project may not need (curl transport,
OPML logs, 3.10+sls3). Worth naming the counter-pressure: contrived interfaces and speculative reuse are a
real cost, not a free win.

- <https://wiki.c2.com/?ContrivedInterfaces>
- <https://wiki.c2.com/?ReuseHasFailed>

## Wire Protocols
```
COBOL (1959)
    |
    v
+---------------------------+
|  Mainframe Procedural Era |
+---------------------------+
    |
    v
PL/I (1964)
    |
    v
C (1972)
    |
    v
+---------------------------+
|  Systems Programming Era  |
+---------------------------+
    |
    +-------------------------------+
    |                               |
    v                               v
Unix C Toolchain (1970s)        C++ (1985)
    |                               |
    |                               v
    |                        Object-Oriented Systems
    |                               |
    v                               v
POSIX / Sockets (1980s)       Java (1995)
    |                               |
    |                               v
    |                        Managed Runtime Era
    |                               |
    v                               v
Network Protocol Implementations   JVM Ecosystem
    |                               |
    +---------------+---------------+
                    |
                    v
              Modern Systems Lineage
                    |
                    v
              Go (2009)
                    |
                    v
              Memory-Safe Systems
                    |
                    v
              Rust (2010)


                +---------------------------------------------+
                |  Protocols Created in the Last 20 Years     |
                +---------------------------------------------+

                (attached to their dominant implementation ecosystems)


C / Unix lineage:
    |
    +-- Web Real-Time Communication (2011)
    |
    +-- Data Distribution Service (modern revisions)
    |
    +-- QUIC Transport Protocol (2012)
    |
    +-- Extended Berkeley Packet Filter instruction set (2014)
    |
    +-- Modern Message Queue Telemetry Transport revisions (2013+)
    |
    +-- Software-Defined Networking OpenFlow protocol (2008)

Java / JVM lineage:
    |
    +-- Apache Kafka wire protocol (2011)
    |
    +-- Apache Avro schema protocol (2009)
    |
    +-- Apache Hadoop Remote Procedure Call protocol (2006)
    |
    +-- Apache Pulsar protocol (2016)

Go lineage:
    |
    +-- gRPC Remote Procedure Call protocol (2015)
    |
    +-- CloudEvents structured event format (2018)
    |
    +-- OpenTelemetry protocol (2019)

Rust lineage:
    |
    +-- Tokio asynchronous runtime protocol conventions (2014+)
    |
    +-- WebAssembly System Interface (2019)
    |
    +-- WebAssembly Component Model (2023)

JavaScript / Web lineage (branches from Java + C toolchains):
    |
    +-- WebSockets protocol (2011)
    |
    +-- Server-Sent Events protocol (2011)
    |
    +-- WebTransport protocol (2022)
    |
    +-- WebGPU shading and compute interface (2023)
```

## Legacy but still Active
### Frontend
| Framework | Open vs Closed Issues (2023–2025) | Closure Rate & Activity | Community Support Signal |
|-----------|-----------------------------------|--------------------------|---------------------------|
| [jQuery](https://github.com/jquery/jquery/issues) | ~78 open vs ~2,297 closed | **~97% closure rate**; issues eventually resolved, but turnaround slower | **Legacy but maintained**; backed by OpenJS Foundation, bug fixes continue but pace is modest |
| [Ember.js](https://github.com/emberjs/ember.js/issues) | ~298 open vs ~6,472 closed | **>95% closure rate**; highly active triage and resolution | **Strong community vitality**; frequent releases, RFCs, and LTS cycles |
| [Mithril.js](https://github.com/MithrilJS/mithril.js/issues) | ~19 open vs hundreds closed | **Healthy closure rate (~90%+)**; smaller volume of issues, many resolved | **Maintenance mode**; project considered feature‑complete, with occasional updates and responsive maintainers |

### Backend
| Modern Concept                     | 1990s Equivalent                                                                 | Specialized Hardware                                   | Specialized Protocols                                                |
|------------------------------------|----------------------------------------------------------------------------------|---------------------------------------------------------|-----------------------------------------------------------------------|
| WebSockets                         | Persistent Transmission Control Protocol sessions, Internet Relay Chat protocol, custom binary protocols over Transmission Control Protocol | None                                                    | Internet Relay Chat protocol, custom binary stream protocols          |
| Server‑Sent Events                 | Long‑held Hypertext Transfer Protocol connections, multipart replace streams, early push‑style Common Gateway Interface scripts | None                                                    | Multipart replace streams, early push‑style Hypertext Transfer Protocol |
| Append‑Only Logs                   | Write‑ahead logs, transaction logs, system log append files, mainframe journal files | Mainframe storage subsystems, redundant array controllers | Journal file formats, transaction log formats                         |
| Real‑Time Asynchronous Streaming   | Asynchronous input/output, select and poll event loops, multicast Real‑time Transport Protocol streams, asynchronous Common Object Request Broker Architecture events | Multicast‑capable network interface cards               | Real‑time Transport Protocol, asynchronous Common Object Request Broker Architecture event protocols |
| Real‑Time Synchronous Streaming    | Blocking Transmission Control Protocol streams, named pipes, Unix domain sockets, synchronous serial links | Synchronous serial adapters, integrated services digital network hardware | Synchronous serial protocols, named pipe protocols                    |
| Real‑Time Asynchronous Indexing    | Incremental indexers such as Verity K2, Fulcrum SearchServer, AltaVista incremental indexing, Lotus Notes background indexing | High‑performance search appliances, symmetric multiprocessing servers | Proprietary incremental indexing protocols                            |
| Real‑Time Synchronous Indexing     | Synchronous index updates in Oracle ConText, IBM STAIRS, mainframe inverted index updates, indexed sequential access method updates | Mainframe indexing hardware, enterprise storage controllers | Indexed sequential access method protocols, synchronous index update protocols |

## Migration: 0 to 100

| Feature Python 2to3 Has                          | AngularJS → Angular Lacks                          | Vue 2 → Vue 3 Lacks                              | React 15 → React 18 Lacks                        |
|--------------------------------------------------|----------------------------------------------------|--------------------------------------------------|--------------------------------------------------|
| AST-based transformation engine                  | No unified AST tool; relies on manual rewrites     | Partial codemod support; not full AST coverage   | Codemods exist but are limited in scope          |
| Declarative, modular fixers                      | No fixers; migration is imperative and manual      | Codemods are imperative, not declarative         | No modular fixers; codemods are ad hoc           |
| Centralized migration tooling (`2to3`)           | No canonical tool; multiple fragmented approaches  | CLI tools exist but lack full coverage           | No single migration tool; relies on community    |
| Stable grammar across versions                   | Full rewrite with new grammar and architecture     | Minor syntax changes; reactivity model shifted   | JSX and lifecycle changes introduce instability  |
| Semantic-aware rewrites                          | No semantic analysis; manual logic refactoring     | Limited semantic awareness in tooling            | Codemods don’t handle semantic context well      |
| Community-wide adoption of toolchain             | Migration paths vary by org; no universal tooling  | Gradual opt-in; no enforced migration path       | Optional adoption; no enforced migration path    |
| Versioned, namespaced standard library           | Angular modules restructured; no direct mapping    | Some modules renamed; partial compatibility      | Mostly compatible, but some APIs deprecated      |
| One-shot transformation with audit clarity       | Requires full rewrite and retesting                | Requires manual review and testing               | Requires manual validation and testing           |
| 80 hours                                               | 1200 hours                                              | 300 hours                                              | 200 hours                                              |


## Flash to HTML5
```
flash_games:
  - title: "Impossible Quiz (HTML5 Fan Port)"
    original_flash_game: "Splapp-Me-Do’s Impossible Quiz"
    html5_port_location: "itch.io"
    price: "$2.99"
    licensing: "Unlicensed"

  - title: "Run 1 (HTML5 Fan Port)"
    original_flash_game: "Joseph Cloutier’s Run"
    html5_port_location: "itch.io"
    price: "$1.50"
    licensing: "Unlicensed"

  - title: "Portal: The Flash Version (HTML5)"
    original_flash_game: "Nitrome/Valve fan mod"
    html5_port_location: "itch.io"
    price: "$2.99"
    licensing: "Unlicensed"

  - title: "Intrusion 2 HTML5"
    original_flash_game: "FlipAnimation’s Intrusion 2"
    html5_port_location: "itch.io"
    price: "$3.50"
    licensing: "Unlicensed"

  - title: "Fancy Pants Demo ↔ Rebundle"
    original_flash_game: "Brad Borne’s Fancy Pants"
    html5_port_location: "itch.io"
    price: "$4.99"
    licensing: "Unlicensed"

why:
  - "Flash libraries and APIs don’t map one-to-one onto modern browser engines, so most studios opted to rebuild games in engines like Unity or Haxe/OpenFL."
  - "When Flash reached end-of-life in 2020, preservation efforts (Flashpoint archive, Ruffle emulator) focused on free access rather than paid HTML5 rewrites."
  - "Paid reissues of Flash classics appeared as native mobile or console apps, not as standalone HTML5 pay-to-play experiences."

next_steps:
  - "Script a crawler (Node.js or Python) to enumerate and audit paid HTML5 ‘Flash ports’ on itch.io by filtering the HTML5 tag and price metadata."
  - "Explore BlueMaxima’s Flashpoint archive and the Ruffle emulator for comprehensive preservation of official Flash titles."
  - "Generate a diagnostic manifest or sample crawler scaffold to support feature lineage, price metadata tracking, and future audit requirements."
```

## CMS Comparison
```
# YAML front matter is a block of metadata defined at the top of a file,
# typically enclosed between triple-dashed lines (---). It's commonly used
# in Markdown and static site generators like Jekyll or Hugo to define
# variables such as title, layout, tags, and more.
# For a detailed reference, see: https://jekyllrb.com/docs/front-matter/

---
methodology:
  issue_volume: >
    Based on the number of GitHub and issue tracker entries
    tagged as bugs or enhancement requests relating to abstraction failures.
  severity: >
    Judged by how often issues force developers to understand underlying implementation details,
    such as schema quirks, tight coupling, or inconsistent APIs.
  community_sentiment: >
    Informed by sentiment across developer platforms including Reddit, StackOverflow,
    and technical blogs—especially threads expressing frustration with abstraction pitfalls.
  tooling_maturity: >
    Assessment of whether SDKs and APIs successfully abstract backend complexity,
    or expose internals through inconsistent specs, edge-case behavior, or documentation gaps.
---

leaky_abstraction_index:
  Storyblok:
    index: 2-3
    notes: >
      Most issues are minor UI quirks or edge-case API behavior.
      Strong abstraction between content and presentation.
  Builder_io:
    index: 3-4
    notes: >
      Few GitHub issues directly related to abstraction leaks.
      Most complaints are about syncing visual editor with custom logic.
  Contentful:
    index: 5-6
    notes: >
      Frequent issues around API rate limits, nested queries, and preview inconsistencies.
      Some abstraction leaks in modeling and SDK behavior.
  Contentstack:
    index: 6-7
    notes: >
      OpenAPI spec inconsistencies, SDK quirks, and schema modeling challenges.
      Manual SDK maintenance suggests abstraction fragility.
  Sanity:
    index: 6-7
    notes: >
      GROQ query language and schema design complexity lead to abstraction leaks.
      Developer complaints about unintuitive modeling.
  Drupal:
    index: 8-9
    notes: >
      Deep coupling of content, presentation, and logic.
      Frequent issues with hooks, theme layer, and render pipeline.
      Leaky by design.
  Nuxt_Content:
    index: 5-6
    notes: >
      SQLite-based content querying introduces complexity in deployment environments.
      Issues with dynamic routing, hydration mismatches, and edge-case caching behavior.
      Markdown component rendering and MDC syntax can expose internal quirks.
  Next_Content:
    index: 6-7
    notes: >
      React Server Components and dynamic routing introduce abstraction leaks.
      Developers often encounter hydration errors, serialization limits, and context boundary confusion.
      The "magic" of server/client boundaries can fail silently or unpredictably.
```

## Utils
* Data Binding (getter/setter)
* Event Handling (handleEvent and IDs)
* Themes (CSSOM)
* Caching (documentFragments)
* Template Cache (lazy loading)

## Closed to Open Source Desktop Publishing
```
(data-transformation
  (SharePoint→phoDav
    (source-structure
      (sites
        (site
          (name "HR")
          (folders
            ("Policies" "Benefits" "Forms"))
          (metadata
            (custom-fields
              ("Author" "ApprovalStatus" "RetentionPeriod")))))
    (target-structure
      (directories
        (root "/srv/phodav/hr")
        (subdirs
          ("policies" "benefits" "forms")))
      (metadata-mapping
        (sidecar-files
          ("Author" → "author.json")
          ("ApprovalStatus" → "status.json")
          ("RetentionPeriod" → "retention.json"))
        (extended-attributes optional)))
    (transformations
      (flatten-hierarchy t)
      (normalize-naming
        (spaces → hyphens)
        (uppercase → lowercase))
      (convert-documents
        (DOCX → ODT or PDF)
        (XLSX → CSV))
      (remove-redundancy
        (duplicate-files → deduplicated)
        (obsolete-metadata → pruned)))))

  (Alfresco→Org-mode
    (source-structure
      (repository
        (folders
          ("Projects" "Reports" "Workflows"))
        (documents
          (types
            ("Text" "Spreadsheet" "Diagram"))
        (metadata
          (tags
            ("Confidential" "Draft" "Final"))
          (workflow-states
            ("Submitted" "Reviewed" "Approved")))))
    (target-structure
      (org-files
        (root "~/org")
        (subtrees
          ("projects" "reports" "workflows"))
        (headings
          (mapped-from filenames))
        (properties
          (tags → :TAG:)
          (workflow-states → TODO keywords)))
      (transformations
        (convert-documents
          (DOCX → Org)
          (PDF → linked)
          (XLSX → table blocks))
        (embed-metadata
          (tags → Org-mode tags)
          (workflow → TODO states))
        (restructure
          (folder-depth → subtree-depth)
          (filename → heading-title))
        (version-control
          (Git-init t)
          (commit-history → audit-trail))
        (publish-pipeline
          (Org-export → HTML/PDF)
          (static-site optional)))))
```
## Frameworks
### Full Stack
| Rank | Project             | Main Repository / Reference URL                                                                       | Estimated Contributors | Estimated Contributors URL                                                                                          | Programming Language | Years of History | Latest PR Merge Date | Latest PR Merge Date URL                                                                                  | Reference URL                                                                              |
|------|---------------------|--------------------------------------------------------------------------------------------------------|------------------------|---------------------------------------------------------------------------------------------------------------------|----------------------|------------------|----------------------|-----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 1    | AEM                 | [ACS AEM Samples](https://github.com/Adobe-Consulting-Services/acs-aem-samples)                         | ~16                    | [Contributors](https://github.com/Adobe-Consulting-Services/acs-aem-samples/graphs/contributors)                     | Java                 | 23               | 2025-03-15           | [Commits](https://github.com/Adobe-Consulting-Services/acs-aem-samples/commits/main)                        | https://github.com/Adobe-Consulting-Services/acs-aem-samples                                 |
| 2    | SailPoint           | [developer.sailpoint.com](https://github.com/sailpoint-oss/developer.sailpoint.com)                      | ~20                    | [Contributors](https://github.com/sailpoint-oss/developer.sailpoint.com/graphs/contributors)                         | Java                 | 20               | 2025-03-20           | [Commits](https://github.com/sailpoint-oss/developer.sailpoint.com/commits/main)                           | https://github.com/sailpoint-oss/developer.sailpoint.com                                     |
| 3    | Dancer (Perl)       | [Dancer](https://github.com/PerlDancer/Dancer)                                                         | ~35                    | [Contributors](https://github.com/PerlDancer/Dancer/graphs/contributors)                                             | Perl                 | 20               | 2025-03-24           | [Commits](https://github.com/PerlDancer/Dancer/commits/main)                                                 | https://github.com/PerlDancer/Dancer                                                         |
| 4    | TiddlyWiki          | [TiddlyWiki/TiddlyWiki5](https://github.com/TiddlyWiki/TiddlyWiki5)                                    | ~40                    | [Contributors](https://github.com/TiddlyWiki/TiddlyWiki5/graphs/contributors)                                        | JavaScript           | 21               | 2025-03-25           | [Commits](https://github.com/TiddlyWiki/TiddlyWiki5/commits/main)                                            | https://github.com/TiddlyWiki/TiddlyWiki5                                                    |
| 5    | uPortal             | [apereo/uPortal](https://github.com/apereo/uPortal)                                                    | ~45                    | [Contributors](https://github.com/apereo/uPortal/graphs/contributors)                                                | Java                 | 20               | 2025-03-21           | [Commits](https://github.com/apereo/uPortal/commits/main)                                                   | https://github.com/apereo/uPortal                                                            |
| 6    | SharePoint          | [SharePoint Developer Repositories](https://learn.microsoft.com/en-us/sharepoint/dev/community/repositories) | ~50                    | n/a                                                                                                                 | C#                   | 24               | 2025-03-28           | n/a                                                                                                       | https://learn.microsoft.com/en-us/sharepoint/dev/community/repositories                      |
| 7    | Catalyst (Perl)     | [Catalyst Runtime](https://github.com/perl-catalyst/catalyst-runtime)                                  | ~55                    | [Contributors](https://github.com/perl-catalyst/catalyst-runtime/graphs/contributors)                                | Perl                 | 20               | 2025-03-20           | [Commits](https://github.com/perl-catalyst/catalyst-runtime/commits/main)                                  | https://github.com/perl-catalyst/catalyst-runtime                                            |
| 8    | Shiny for Python    | [py-shiny](https://github.com/posit-dev/py-shiny/)                                                     | ~60                    | [Contributors](https://github.com/posit-dev/py-shiny/graphs/contributors)                                          | Python               | 3                | 2025-03-19           | [Commits](https://github.com/posit-dev/py-shiny/commits/main)                                               | https://github.com/posit-dev/py-shiny/                                                       |
| 9    | Budibase            | [Budibase/budibase](https://github.com/Budibase/budibase)                                              | ~80                    | [Contributors](https://github.com/Budibase/budibase/graphs/contributors)                                           | JavaScript           | 3                | 2025-03-22           | [Commits](https://github.com/Budibase/budibase/commits/main)                                                | https://github.com/Budibase/budibase                                                         |
| 10   | Dancer2 (Perl)      | [Dancer2](https://github.com/PerlDancer/Dancer2)                                                       | ~100                   | [Contributors](https://github.com/PerlDancer/Dancer2/graphs/contributors)                                          | Perl                 | 13               | 2025-03-26           | [Commits](https://github.com/PerlDancer/Dancer2/commits/main)                                                | https://github.com/PerlDancer/Dancer2                                                        |
| 11   | SuiteCRM            | [salesagility/SuiteCRM](https://github.com/salesagility/SuiteCRM)                                      | ~120                   | [Contributors](https://github.com/salesagility/SuiteCRM/graphs/contributors)                                       | PHP                  | 12               | 2025-03-25           | [Commits](https://github.com/salesagility/SuiteCRM/commits/master)                                          | https://github.com/salesagility/SuiteCRM                                                     |
| 12   | Backdrop CMS        | [backdrop/backdrop](https://github.com/backdrop/backdrop)                                              | ~136                   | [Contributors](https://github.com/backdrop/backdrop/graphs/contributors)                                           | PHP                  | 10               | 2025-03-23           | [Commits](https://github.com/backdrop/backdrop/commits/main)                                                 | https://github.com/backdrop/backdrop                                                         |
| 13   | Alfresco CMS        | [Alfresco/alfresco-community-repo](https://github.com/Alfresco/alfresco-community-repo)                | ~150                   | [Contributors](https://github.com/Alfresco/alfresco-community-repo/graphs/contributors)                            | Java                 | 20               | 2025-03-18           | [Commits](https://github.com/Alfresco/alfresco-community-repo/commits/main)                                | https://github.com/Alfresco/alfresco-community-repo                                          |
| 14   | eXo Platform        | [exoplatform/platform](https://github.com/exoplatform/platform)                                        | ~180                   | [Contributors](https://github.com/exoplatform/platform/graphs/contributors)                                        | Java                 | 13               | 2025-03-24           | [Commits](https://github.com/exoplatform/platform/commits/master)                                            | https://github.com/exoplatform/platform                                                      |
| 15   | Gollum              | [gollum/gollum](https://github.com/gollum/gollum)                                                      | ~200                   | [Contributors](https://github.com/gollum/gollum/graphs/contributors)                                               | Ruby                 | 18               | 2025-03-25           | [Commits](https://github.com/gollum/gollum/commits/main)                                                     | https://github.com/gollum/gollum                                                             |
| 16   | Shiny for R         | [rstudio/shiny](https://github.com/rstudio/shiny)                                                    | ~250                   | [Contributors](https://github.com/rstudio/shiny/graphs/contributors)                                               | R                    | 13               | 2025-03-21           | [Commits](https://github.com/rstudio/shiny/commits/main)                                                   | https://github.com/rstudio/shiny                                                             |
| 17   | Liferay             | [liferay/liferay-portal](https://github.com/liferay/liferay-portal)                                  | ~300                   | [Contributors](https://github.com/liferay/liferay-portal/graphs/contributors)                                      | Java                 | 25               | 2025-03-22           | [Commits](https://github.com/liferay/liferay-portal/commits/main)                                            | https://github.com/liferay/liferay-portal                                                    |
| 18   | Jekyll              | [jekyll/jekyll](https://github.com/jekyll/jekyll)                                                    | ~320                   | [Contributors](https://github.com/jekyll/jekyll/graphs/contributors)                                               | Ruby                 | 17               | 2025-03-30           | [Commits](https://github.com/jekyll/jekyll/commits/main)                                                     | https://github.com/jekyll/jekyll                                                              |
| 19   | Hugo                | [gohugoio/hugo](https://github.com/gohugoio/hugo)                                                    | ~340                   | [Contributors](https://github.com/gohugoio/hugo/graphs/contributors)                                               | Go                   | 12               | 2025-03-28           | [Commits](https://github.com/gohugoio/hugo/commits/main)                                                     | https://github.com/gohugoio/hugo                                                              |
| 20   | FastAPI             | [FastAPI/FastAPI](https://github.com/FastAPI/FastAPI)                                                | ~350                   | [Contributors](https://github.com/FastAPI/FastAPI/graphs/contributors)                                             | Python               | 7                | 2025-03-30           | [Commits](https://github.com/FastAPI/FastAPI/commits/main)                                                   | https://github.com/FastAPI/FastAPI                                                            |
| 21   | Phoenix (Elixir)    | [phoenixframework/phoenix](https://github.com/phoenixframework/phoenix)                              | ~400                   | [Contributors](https://github.com/phoenixframework/phoenix/graphs/contributors)                                    | Elixir               | 10               | 2025-03-27           | [Commits](https://github.com/phoenixframework/phoenix/commits/main)                                          | https://github.com/phoenixframework/phoenix                                                  |
| 22   | Mojolicious (Perl)  | [mojolicious/mojo](https://github.com/mojolicious/mojo/)                                             | ~420                   | [Contributors](https://github.com/mojolicious/mojo/graphs/contributors)                                            | Perl                 | 14               | 2025-03-22           | [Commits](https://github.com/mojolicious/mojo/commits/main)                                                  | https://github.com/mojolicious/mojo/                                                         |
| 23   | Yii                 | [yiisoft/yii2](https://github.com/yiisoft/yii2)                                                    | ~500                   | [Contributors](https://github.com/yiisoft/yii2/graphs/contributors)                                                | PHP                  | 17               | 2025-03-26           | [Commits](https://github.com/yiisoft/yii2/commits/main)                                                      | https://github.com/yiisoft/yii2                                                               |
| 24   | Flask               | [pallets/flask](https://github.com/pallets/flask)                                                  | ~700                   | [Contributors](https://github.com/pallets/flask/graphs/contributors)                                               | Python               | 15               | 2025-04-01           | [Commits](https://github.com/pallets/flask/commits/main)                                                     | https://github.com/pallets/flask                                                              |
| 25   | MeteorJS            | [meteor/meteor](https://github.com/meteor/meteor)                                                  | ~760                   | [Contributors](https://github.com/meteor/meteor/graphs/contributors)                                               | JavaScript           | 13               | 2025-03-29           | [Commits](https://github.com/meteor/meteor/commits/devel)                                                    | https://github.com/meteor/meteor                                                              |
| 26   | Laravel             | [laravel/laravel](https://github.com/laravel/laravel)                                              | ~1,000                 | [Contributors](https://github.com/laravel/laravel/graphs/contributors)                                             | PHP                  | 14               | 2025-03-31           | [Commits](https://github.com/laravel/laravel/commits/main)                                                   | https://github.com/laravel/laravel                                                            |
| 27   | Drupal              | [drupal/drupal](https://github.com/drupal/drupal)                                                  | ~1,500                 | [Contributors](https://github.com/drupal/drupal/graphs/contributors)                                               | PHP                  | 24               | 2025-03-24           | [Commits](https://github.com/drupal/drupal/commits/9.x)                                                      | https://github.com/drupal/drupal                                                              |
| 28   | Django              | [django/django](https://github.com/django/django)                                                  | ~2,000                 | [Contributors](https://github.com/django/django/graphs/contributors)                                               | Python               | 20               | 2025-03-31           | [Commits](https://github.com/django/django/commits/main)                                                     | https://github.com/django/django                                                              |
| 29   | Symfony             | [symfony/symfony](https://github.com/symfony/symfony)                                              | ~3,920                 | [Contributors](https://github.com/symfony/symfony/graphs/contributors)                                             | PHP                  | 20               | 2025-03-30           | [Commits](https://github.com/symfony/symfony/commits/main)                                                   | https://github.com/symfony/symfony                                                            |
| 30   | Ruby on Rails       | [Rails Contributors](https://contributors.rubyonrails.org/) (or [rails/rails](https://github.com/rails/rails)) | ~6,900                 | [Contributors](https://github.com/rails/rails/graphs/contributors)                                                 | Ruby                 | 21               | 2025-04-02           | [Commits](https://github.com/rails/rails/commits/main)                                                       | https://contributors.rubyonrails.org/                                                         |

### MVC App Server Request/Response Lifecyle Comparison
| Aspect | Laravel (PHP) -- Similar Syntax | Flask (Python) -- Different Semantics | Ruby on Rails (Ruby) -- Similar Semantics |
|--------|--------------------------------|--------------------------------------|-------------------------------------------|
| Routing Syntax | Declarative routes or annotations that map cleanly to controller methods | When using Flask Blueprints, routing still relies on decorators that look declarative, but each decorator binds the route to a Blueprint object at import time; this resembles Laravel's grouped routes or controller namespaces in syntax, yet lacks Laravel's centralized, framework-managed routing layer, making behavior dependent on module import order rather than a predictable registration phase | Rails uses a centralized routing file (config/routes.rb) with deterministic evaluation order; routes map to controller actions through a predictable, framework-managed registration phase |
| Controller Structure | Controllers are classes with a framework-managed lifecycle, automatic dependency resolution, and predictable construction via the container | Even when using Flask-Injector to enable constructor-style dependency injection, Flask does not provide true controllers; route handlers remain plain functions or lightweight classes whose construction is tied to import time rather than a framework-managed lifecycle, making them superficially similar to Laravel controllers in syntax but fundamentally different in behavior | Rails controllers are classes inheriting from ApplicationController, with a predictable lifecycle, filters, and framework-managed instantiation; dependencies are typically resolved through conventions or explicit initialization, not import timing |
| Middleware Behavior | Predictable pipeline with global and per-route middleware | Decorators can resemble middleware but don't form a pipeline; execution order depends on import timing | Rails uses Rack middleware with a deterministic stack defined in config/application.rb; before/after filters inside controllers are executed in a predictable order |
| Dependency Injection | Robust container with auto-resolution and binding rules | With Flask-Injector, dependencies can be passed into functions or lightweight classes using constructor-style injection, but this does not create a true application-managed lifecycle; objects are instantiated when modules are imported or when routes are registered, not through a centralized container like Laravel's, making DI appear syntactically familiar while remaining semantically shallow and timing-dependent | Rails does not use a DI container by default; dependencies are typically resolved through autoloading, module mixins, or explicit instantiation, but lifecycle is still deterministic because controller objects are created per request by the framework |
| Configuration Model | Centralized config files with environment-driven overrides | Configuration is Python code; execution order and import timing matter | Rails uses a centralized config directory with environment-specific overrides; configuration is loaded in a deterministic boot sequence managed by the framework |
| Request Lifecycle | Structured: middleware -> controller -> response -> middleware | Once a request matches a route, Flask immediately executes the associated function without passing through a framework-managed controller lifecycle or middleware pipeline | Rails has a deterministic request lifecycle: Rack middleware -> routing -> controller instantiation -> filters -> action -> rendering -> middleware return path |
| Error Handling | Framework catches exceptions and routes them through handlers | Errors propagate unless explicitly caught; decorators don't provide Laravel-style safety nets | Rails has centralized exception handling with rescue_from, middleware-level handlers, and predictable fallback behavior |
| State & Context | Request/app context resolved via container | Request/app context stored in a per-request global that acts like a globally accessible object whose value appears shared across the application, but is actually recreated for every incoming request -- which introduces risks such as accidental re-entry into the request lifecycle, similar to a Laravel application invoking the Request object or a request-bound facade before the framework has fully entered the HTTP cycle | Rails request state is encapsulated in controller instances and Rack env; no global request object exists, and state is isolated per request through framework-managed instantiation |
| Route Parameters | Strongly typed and validated via routing system | Parsed dynamically; type conversion is manual unless using extensions | Rails extracts route parameters deterministically and passes them to controller actions as method arguments or via params hash |
| Security Defaults | CSRF, auth guards, validation built-in | Minimal; security must be added manually via extensions | Rails includes CSRF protection, strong parameters, and secure defaults for cookies, sessions, and form handling |
| App Context | Laravel's container resolves context automatically and predictably | Flask's app/request context must be explicitly pushed or is implicitly active only during requests | Rails maintains application context through the framework boot sequence and per-request controller instantiation; no manual context pushing is required |
| Pre- and Post- Gotchas | Laravel's before/after hooks and middleware ordering are explicit and predictable | The order in which decorators, extensions, and application objects are imported or created can cause route handlers, decorators, or extensions to behave differently depending on the exact moment they were attached -- a timing-dependent issue that cannot occur in Laravel because Laravel's service providers, middleware, and routing are initialized in a fixed, framework-controlled order | Rails before_action and after_action filters run in a deterministic order; middleware stack is fixed at boot time and not affected by import timing |
| Constructor Injection Enforcement | Laravel enforces constructor injection naturally: controllers are instantiated by the container, dependencies are resolved predictably, and any attempt to bypass constructor injection (e.g., resolving services manually inside methods) is considered an anti-pattern | Flask-Injector can enforce constructor-style injection on classes or functions, but enforcement is shallow: Flask does not instantiate controllers through a container, so constructor injection only applies at import or registration time; this means enforcement cannot guarantee lifecycle correctness, cannot prevent service-locator fallbacks, and cannot ensure that all dependencies are resolved through constructors the way Laravel's container guarantees | Rails does not enforce constructor injection; controllers are instantiated per request with no DI container, but lifecycle is deterministic and does not depend on import timing |
| Non-Deterministic States | Laravel's behavior is largely deterministic: service providers load in a fixed order, middleware pipelines are explicit, route registration is centralized, and request lifecycle state is stable; nondeterminism typically only arises from external systems (queues, caches, async jobs) rather than the framework itself | Flask can exhibit nondeterministic behavior due to import-order-dependent Blueprint registration, decorator execution timing, extension initialization order, context stack push/pop timing, and Flask-Injector's dependency resolution occurring at import or registration time rather than at a controlled lifecycle stage; these timing-sensitive states can cause handlers, dependencies, or context values to differ between runs even when the code is unchanged | Rails behavior is deterministic: autoloading, routing, middleware, and controller instantiation follow a fixed boot sequence; nondeterminism is limited to external systems, not framework internals |
| Request Lifecycle (Timing + Tests + Concurrency) | Runtime behavior is deterministic; automated tests behave consistently; heisenbugs are rare; mocks resolve predictably. **Concurrency:** *thread-per-request leads to paging, disk i/o, and latency amplification* | Runtime behavior depends on import timing; automated tests may pass or fail depending on module import order; heisenbugs are common; mocks may attach too late. **Concurrency:** Flask does not suffer from thread-per-request collapse; async workers avoid paging, disk i/o, and latency amplification. | Runtime behavior is deterministic; automated tests behave consistently; heisenbugs are rare; mocks are stable. **Concurrency:** *thread-per-request leads to paging, disk i/o, and latency amplification* |
| Response Lifecycle (Timing + Tests + Concurrency) | Runtime behavior is deterministic; automated tests behave consistently; heisenbugs are rare; mocks behave predictably. **Concurrency:** *thread-per-request leads to paging, disk i/o, and latency amplification* | Runtime behavior depends on import timing; automated tests may see different response shapes; heisenbugs are common; mocks may attach too late. **Concurrency:** Flask does not suffer from thread-per-request collapse; async workers avoid paging, disk i/o, and latency amplification. | Runtime behavior is deterministic; automated tests behave consistently; heisenbugs are rare; mocks are stable. **Concurrency:** *thread-per-request leads to paging, disk i/o, and latency amplification* |
| Middleware Lifecycle (Timing + Tests + Concurrency) | Runtime behavior is deterministic; automated tests behave consistently; heisenbugs are rare; mocks behave predictably. **Concurrency:** *thread-per-request leads to paging, disk i/o, and latency amplification* | Runtime behavior depends on import timing; automated tests may see different middleware effects; heisenbugs are common; mocks may attach too late. **Concurrency:** Flask does not suffer from thread-per-request collapse; async workers avoid paging, disk i/o, and latency amplification. | Runtime behavior is deterministic; automated tests behave consistently; heisenbugs are rare; mocks are stable. **Concurrency:** *thread-per-request leads to paging, disk i/o, and latency amplification* |

### Frontend
| Library         | Language   | Deprecated Library                | Modern Drop‑In Replacement | API Compatibility | GitHub URL                                                         |
|-----------------|------------|-----------------------------------|----------------------------|-------------------|--------------------------------------------------------------------|
| jQuery          | JavaScript | jQuery                            | Cash                       | True              | [github.com/fabiospampinato/cash](https://github.com/fabiospampinato/cash) |
| Moment.js       | JavaScript | Moment.js                         | Day.js                     | True              | [github.com/iamkun/dayjs](https://github.com/iamkun/dayjs)          |
| Lodash          | JavaScript | Lodash (CommonJS version)         | lodash‑es                  | True              | [github.com/lodash/lodash](https://github.com/lodash/lodash)         |
| RequireJS       | JavaScript | RequireJS                         | curl.js                    | True              | [github.com/cujojs/curl](https://github.com/cujojs/curl)             |

| Library         | Language   | Deprecated Library | Modern Drop‑In Replacement | API Compatibility | GitHub URL                                                         |
|-----------------|------------|--------------------|----------------------------|-------------------|--------------------------------------------------------------------|
| jQuery          | JavaScript | jQuery             | Cash                       | True              | [github.com/fabiospampinato/cash](https://github.com/fabiospampinato/cash) |
| Moment.js       | JavaScript | Moment.js          | Luxon                      | False             | [github.com/moment/luxon](https://github.com/moment/luxon)           |
| Lodash          | JavaScript | Lodash             | Ramda                      | False             | [github.com/ramda/ramda](https://github.com/ramda/ramda)             |
| Axios           | JavaScript | Axios              | Ky                         | False             | [github.com/sindresorhus/ky](https://github.com/sindresorhus/ky)       |
| RequireJS       | JavaScript | RequireJS          | SystemJS                   | False             | [github.com/systemjs/systemjs](https://github.com/systemjs/systemjs) |
| Blueprint CSS   | CSS        | Blueprint CSS      | Bulma                      | False             | [github.com/jgthms/bulma](https://github.com/jgthms/bulma)             |

## Resources
* https://github.com/transpiler/awesome-transpiler
* https://pinia.vuejs.org/cookbook/
* https://alpinejs.dev/components

## Safe Subsetting
```
frameworks:
  - name: "Hyperapp"
    year: 2017
    url: "https://hyperapp.dev"
    description: "A minimalist framework focused on simplicity and functional programming, usable directly in the browser."
  - name: "HTM"
    year: 2018
    url: "https://github.com/developit/htm"
    description: "A lightweight library for JSX-like syntax without compilation, compatible with frameworks like Preact."
  - name: "Lit"
    year: 2018
    url: "https://lit.dev"
    description: "A library for building web components using native browser APIs, without requiring a build process."
  - name: "Alpine.js"
    year: 2019
    url: "https://alpinejs.dev"
    description: "A lightweight framework for declarative, reactive UI, easily usable without Node.js or compilation."
  - name: "Petite-Vue"
    year: 2021
    url: "https://github.com/vuejs/petite-vue"
    description: "A minimalist subset of Vue.js, focused on progressive enhancement and browser-native use."
```

## Freelancing
* https://madewithvuejs.com/blog/why-it-doesnt-matter-which-javascript-framework-you-choose

## Form Validation
### vee-validate
| **Technique**                      | **Purpose**                                                  | **DOM Leaky Abstraction Root Cause**                                  | **Documentation URL**                                               |
|-----------------------------------|--------------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------|
| `data-vv-validate-on="blur"`      | Delays validation until input is committed                  | DOM emits `input` events before user intent is epistemically settled  | [VeeValidate: Validation Triggers](https://vee-validate.logaretm.com/v4/guide/forms/#validation-triggers) |
| `nextTick()` + `until()`          | Ensures validation settles before reacting                  | Vue's reactivity pipeline races ahead of DOM mutation visibility      | [Vue: nextTick](https://vuejs.org/api/general.html#nexttick) · [VueUse: until](https://vueuse.org/core/until/) |
| Avoid `validate-on="input"`       | Prevents premature validation on touch devices              | Touch devices emit synthetic `input` events on partial composition    | [VeeValidate: Avoid Input Trigger](https://vee-validate.logaretm.com/v4/guide/forms/#validation-triggers) |
| Use `handleSubmit()`              | Centralizes validation before triggering downstream actions | Form submission bypasses intermediate DOM state, enforcing batch logic| [VeeValidate: handleSubmit](https://vee-validate.logaretm.com/v4/guide/forms/#handlesubmit) |

### valibot
| **Technique**                          | **Purpose**                                                  | **DOM Leaky Abstraction Root Cause**                                  | **Documentation URL**                                               |
|---------------------------------------|--------------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------|
| `valibot.safeParse()`                 | Validates input against schema without throwing              | DOM input state may be incomplete or transient during parse           | [Valibot: safeParse](https://valibot.dev/api/core/safeParse)        |
| `valibot.transform()`                 | Applies coercion or normalization before validation          | DOM values often arrive as strings, masking semantic intent           | [Valibot: transform](https://valibot.dev/api/core/transform)        |
| `valibot.union()`                     | Allows multiple schema interpretations for flexible input    | DOM ambiguity in field types (e.g. date vs string)                    | [Valibot: union](https://valibot.dev/api/core/union)                |
| Manual `onBlur` + `safeParse()`       | Defers validation until user commits input                   | DOM emits premature `input` events before epistemic intent is settled| [Valibot: Usage Guide](https://valibot.dev/docs/getting-started)    |
| Centralized `handleSubmit()` wrapper | Batches validation and submission logic                      | DOM form state may be inconsistent across fields during interaction   | [Valibot: Form Integration](https://valibot.dev/docs/integrations/react-hook-form) |

## Product Roadmapping
| **Concrete Abstractions (Commoditized Features)**    | **Leaky Abstractions (Custom Code Requirements)**                |
|------------------------------------------------------|------------------------------------------------------------------|
| Basic components like buttons, modals, and forms in no-code tools (React, Vue, Svelte, Solid.js). | Advanced custom components with specific business logic or unique interactivity. |
| General UI templates or themes provided by no-code tools.       | Highly customized designs requiring precise styling or animations. |
| Simple state management for basic applications.                  | Complex state management involving multiple data sources or asynchronous actions. |
| Standard API integrations (e.g., connecting to common services like Stripe or Twilio). | Custom API integrations with non-standard protocols or authentication mechanisms. |
| Standardized data visualization widgets (abstracting D3.js-like capabilities). | Creating bespoke, domain-specific data visualizations.             |
| Drag-and-drop functionality for building dashboards or reports.  | Performance optimizations for large-scale dynamic applications.   |
| Responsive layouts generated automatically by frameworks/tools.  | Tailored responsiveness for niche devices or screen configurations. |
| Built-in routing for simple SPAs.                                 | Advanced routing mechanisms (e.g., conditional or nested routing). |
| One-size-fits-all performance tuning tools.                      | Low-level performance tuning, like optimizing rendering or memory usage. |

## User Stories
| Step | Description | Reference |
|------|-------------|-----------|
| **Nuxt 2 to Nuxt Bridge** | Upgrade Nuxt 2 to the latest version, install Nuxt Bridge, update `nuxt.config.js`, and change commands to use `nuxt2`. | [Nuxt Bridge Overview](https://nuxt.com/docs/bridge/overview) |
| **Nuxt Bridge to Nuxt 3** | Install Nuxt 3, update `nuxt.config.js` to use Nuxt 3 features, and migrate plugins and middleware to the new format. | [Nuxt 3 Migration Overview](https://nuxt.com/docs/migration/overview) |
| **Webpack-Dev-Server to Nitro** | Replace `webpack-dev-server` with Nitro by updating the build and server configuration in `nuxt.config.js`. | [What's New With Nuxt 3](https://dev.to/muhammederdinc/whats-new-with-nuxt-3-1fo8) |
| **Vuex to Pinia** | Install Pinia, restructure Vuex modules into Pinia stores, and update state management logic. | [Migrating from Vuex to Pinia](https://pinia.vuejs.org/cookbook/migration-vuex.html) |
| **Webpack to Vite** | Install Vite, update `package.json` scripts, replace `webpack.config.js` with `vite.config.js`, and configure Vite plugins. | [Migrating from Webpack to Vite](https://www.sitepoint.com/webpack-vite-migration/) |
| **Babel to Esbuild** | Install Esbuild, update build scripts to use Esbuild, and configure Esbuild options in `vite.config.js`. | [Replacing Babel with Esbuild](https://jackburgess.dev/blog/babel-no-more) |
| **Jest to Vitest** | Install Vitest, update test configuration files, and modify `package.json` scripts to use Vitest. | [Convert Jest to Vitest](https://dev.to/keploy/convert-jest-to-vitest-a-complete-migration-guide-6oc) |

## Framework Agnostic Component Libraries
* https://ark-ui.com/

## Dependency Injection
* https://blog.logrocket.com/dependency-injection-react/
* https://vuejs.org/guide/components/provide-inject
* https://www.patterns.dev/vue/provide-inject/
* https://github.com/vuejs/vue/issues/12667

### Angular.js vs Python Injection
| AngularJS $injector Method | Python injector Equivalent |
|----------------------------|----------------------------|
| $injector.get(name) | Injector.get(ClassType) |
| $injector.instantiate(Type) | Injector.create_object(ClassType) |
| $injector.invoke(fn, [self], [locals]) | Injector.call_with_injection(fn) |
| provider | Module + @provider |
| factory | Module + @provider (factory pattern implemented in Python) |
| service | Class bound via @provider returning an instance |
| value | @provider returning a literal value |
| $inject annotation | @inject + Python type annotations |
| inline array annotation | @inject + explicit type annotations |
| $injector.has(name) | try: injector.get(ClassType) except Exception: ... |
| $injector.annotate(fn) | def fn(x: SomeType) -> None: ... |
| $injector.strictDi | # Python injector always requires explicit types |
| locals override in invoke/instantiate | injector = Injector([BaseModule(), OverrideModule()]) |
| global application injector | injector = Injector([AppModule()]); service = injector.get(Service) |

## Schema Based Dependencies
| Aspect | Service Locator | RADICORE Framework | How it avoids DI | Radicore Data Dictionary Example | Postgres Equivalent to Radicore Schema | Python Equivalent Idiom (PEP Quote) |
|--------|----------------|--------------------|------------------|----------------------------------|----------------------------------------|-------------------------------------|
| Pattern Type | anti-pattern in DI | Full RAD framework | not using containers or injection mechanisms | automatically generates CRUD scripts | cust_id SERIAL PRIMARY KEY, name TEXT, address TEXT | Explicit is better than implicit. |
| Dependency Handling | fetched at runtime | explicit via database schema | derived directly from schema metadata | cust_id, name, address drives form and validation code | cust_id SERIAL PRIMARY KEY, name VARCHAR(100), address VARCHAR(255) | In the face of ambiguity, refuse the temptation to guess. |
| Transparency | hidden inside locator lookups | visible in transaction scripts and schema | explicit in generated transaction scripts | field types, constraints, and relationships | order_id SERIAL PRIMARY KEY, cust_id INT REFERENCES customer(cust_id), total NUMERIC | Readability counts. |
| Coupling | container API | database schema | anchoring logic in database definitions | order links to customer via foreign key | fk_customer FOREIGN KEY (cust_id) REFERENCES customer(cust_id) | Special cases aren't special enough to break the rules. |
| Testing | must configure locator | schema-driven mocks | schema-driven artifacts | mocked to simulate different table states | INSERT INTO customer ... with test data | Errors should never pass silently. |
| Philosophy | obscures design | database-first | "no DI needed" — schema drives everything | validation rules, e.g. email regex | email_chk CHECK (email ~* '^[^@]+@[^@]+$') | Simple is better than complex. |

## Decoupling a component from Nuxt to Vue for JSFiddle
```
# Step 1: Extract the Vue Component
component:
  file: MyComponent.vue
  content: |
    <template>
      <div>
        <label for="wiki-select">Choose an article:</label>
        <select id="wiki-select" v-model="selectedOption">
          <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
        </select>
        <p>Selected option: {{ selectedOption }}</p>
      </div>
    </template>

    <script>
    export default {
      props: {
        options: {
          type: Array,
          required: true
        },
        selectedOption: {
          type: String,
          default: null
        }
      },
      methods: {
        foo(selectedOption) {
          console.log('Selected option changed:', selectedOption);
        }
      }
    };
    </script>

# Step 2: Extract the Vuex Store
store:
  file: store.js
  content: |
    import Vue from 'vue';
    import Vuex from 'vuex';
    import axios from 'axios';

    Vue.use(Vuex);

    export default new Vuex.Store({
      state: {
        options: [],
        selectedOption: null
      },
      mutations: {
        setOptions(state, options) {
          state.options = options;
        },
        setSelectedOption(state, option) {
          state.selectedOption = option;
        }
      },
      actions: {
        fetchOptions({ commit }) {
          const script = document.createElement('script');
          const callbackName = 'foo';
          
          window[callbackName] = (response) => {
            commit('setOptions', response.query.search.map(item => item.title));
          };

          const url = `https://en.wikipedia.org/w/api.php?action=query&format=json&list=search&srsearch=vue&origin=*&callback=${callbackName}`;
          script.src = url;
          document.body.appendChild(script);
          script.onload = () => {
            document.body.removeChild(script);
            delete window[callbackName];
          };
          script.onerror = (error) => {
            console.error('Error fetching options:', error);
            document.body.removeChild(script);
            delete window[callbackName];
          };
        }
      }
    });

# Step 3: Create the Main Entry File
main:
  file: main.js
  content: |
    import Vue from 'vue';
    import App from './MyComponent.vue';
    import store from './store';

    new Vue({
      store,
      render: h => h(App)
    }).$mount('#app');

# Step 4: Create an HTML File
html:
  file: index.html
  content: |
    <!DOCTYPE html>
    <html>
    <head>
      <meta charset="UTF-8">
      <title>Standalone Vue Component with Vuex</title>
      <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
      <script src="https://cdn.jsdelivr.net/npm/vuex@3.6.2/dist/vuex.js"></script>
      <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
      <script src="./main.js" defer></script>
    </head>
    <body>
      <div id="app"></div>
    </body>
    </html>

# Summary
summary: |
  By following these steps, you can decouple a Vue component with a Vuex store from a Nuxt.js project and package it for use in a GitHub Gist. This process involves extracting the component and store, creating a main entry file, and setting up an HTML file to load the application.
```


## Vue2 to Vue3
```
lifecycle_methods:
  mounting:
    vue2: 'mounted'
    vue3: 'onMounted'
  updating:
    vue2: 'updated'
    vue3: 'onUpdated'
  unmounting:
    vue2: 'beforeDestroy'
    vue3: 'onBeforeUnmount'
  before_mount:
    vue2: 'beforeMount'
    vue3: 'onBeforeMount'
  before_update:
    vue2: 'beforeUpdate'
    vue3: 'onBeforeUpdate'
  destroy:
    vue2: 'destroyed'
    vue3: 'onUnmounted'
```

```
vue_lifecycle_methods:
  vue2:
    beforeCreate: 
      description: "Called synchronously after the instance has been initialized, before data observation and event/watcher setup."
    created:
      description: "Called synchronously after the instance is created. At this point, the instance has finished processing options, which means the following have been set up: data observation, computed properties, methods, and watchers, though it has not yet been mounted to the DOM."
    beforeMount:
      description: "Called right before the mounting begins: the render function is about to be called for the first time."
    mounted:
      description: "Called after the instance has been mounted, where el is replaced by the newly created vm.$el. If the root instance is mounted to an in-document element, vm.$el will also be in-document when mounted is called."
    beforeUpdate:
      description: "Called when data changes, before the DOM is patched."
    updated:
      description: "Called after a data change causes the DOM to be re-rendered and patched."
    activated:
      description: "Called when a kept-alive component is activated."
    deactivated:
      description: "Called when a kept-alive component is deactivated."
    beforeDestroy:
      description: "Called right before a Vue instance is destroyed."
    destroyed:
      description: "Called after a Vue instance has been destroyed."
  vue3:
    beforeCreate:
      description: "Called right after the instance has been initialized, before data observation and event/watcher setup."
    created:
      description: "Called after the instance is created. At this point, the instance has finished processing options, which means the following have been set up: reactive data, computed properties, methods, and watchers, though it has not yet been mounted."
    beforeMount:
      description: "Called right before the mounting begins: the render function is about to be called for the first time."
    mounted:
      description: "Called after the instance has been mounted. At this point, the el property is replaced by the newly created vm.$el. If the root instance is mounted on an in-document element, vm.$el will also be in-document."
    beforeUpdate:
      description: "Called when data changes, before the virtual DOM is patched."
    updated:
      description: "Called after a data change causes the virtual DOM to be re-rendered and patched."
    beforeUnmount:
      description: "Called right before a component instance is unmounted."
    unmounted:
      description: "Called after a component instance is unmounted."
    activated:
      description: "Called when a kept-alive component is activated."
    deactivated:
      description: "Called when a kept-alive component is deactivated."
    errorCaptured:
      description: "Called when an error from a descendant component is captured."
```

## Vuex to Pinia
```
lifecycle_methods:
  store_initialization:
    vuex: 'store'
    pinia: 'createPinia'
  state_definition:
    vuex: 'state'
    pinia: 'state'
  getters:
    vuex: 'getters'
    pinia: 'getters'
  actions:
    vuex: 'actions'
    pinia: 'actions'
  mutations:
    vuex: 'mutations'
    pinia: 'no direct equivalent (use actions or composition API)'
  modules:
    vuex: 'modules'
    pinia: 'no direct equivalent (use multiple stores)'
  plugins:
    vuex: 'plugins'
    pinia: 'plugins'
  state_access:
    vuex: 'this.$store.state'
    pinia: 'useStore().$state'
  commit:
    vuex: 'this.$store.commit'
    pinia: 'useStore().$patch'
  dispatch:
    vuex: 'this.$store.dispatch'
    pinia: 'useStore().$patch or direct action call'
  strict_mode:
    vuex: 'strict'
    pinia: 'no direct equivalent (use devtools or custom logic)'
  hot_module_replacement:
    vuex: 'store.hotUpdate'
    pinia: 'not needed (store is reactive by default)'
```
### Directives
#### v-for adapter
```
<template>
  <div>
    <!-- Base case: if there are items, do the following -->
    <template v-if="hasItems">
      <!-- Render the first item using a scoped slot -->
      <slot :item="head"></slot>
      <!-- Recursively render the rest of the items if any -->
      <recursive-list v-if="hasTail" :items="tail">
        <!-- Pass the scoped slot through -->
        <template v-slot="slotProps">
          <slot :item="slotProps.item"></slot>
        </template>
      </recursive-list>
    </template>
  </div>
</template>

<script>
export default {
  name: "RecursiveList",
  props: {
    items: {
      type: Array,
      required: true,
    },
  },
  computed: {
    hasItems() {
      return this.items && this.items.length > 0;
    },
    head() {
      return this.items[0];
    },
    tail() {
      return this.items.slice(1);
    },
    hasTail() {
      return this.items.length > 1;
    },
  },
};
</script>
```

```
<template>
  <div>
    <recursive-list :items="myList">
      <!-- Define how to render each item via a scoped slot -->
      <template v-slot="{ item }">
        <div class="list-item">{{ item }}</div>
      </template>
    </recursive-list>
  </div>
</template>

<script>
import RecursiveList from './RecursiveList.vue';

export default {
  name: "App",
  components: { RecursiveList },
  data() {
    return {
      myList: ["Apple", "Banana", "Cherry", "Date"],
    };
  },
};
</script>
```

## Vue2
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Vue with Vuex and Axios</title>
  <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/vuex@3.6.2/dist/vuex.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
</head>
<body>
  <div id="app">
    <dropdown-component></dropdown-component>
  </div>

  <script>
    // Vuex Store
    const store = new Vuex.Store({
      state: {
        options:  [
    { question: 'onboarding_sec_ques_born_city' },
    { question: 'onboarding_sec_ques_first_street' },
    { question: 'onboarding_sec_ques_oldest_cousin' },
    { question: 'onboarding_sec_ques_partner_meet' },
    { question: 'onboarding_sec_ques_first_pet' },
    { question: 'onboarding_sec_ques_childhood_hero' },
    { question: 'onboarding_sec_ques_fav_movie' },
    { question: 'onboarding_sec_ques_city_mom' },
    { question: 'onboarding_sec_ques_heirloom' },
    { question: 'onboarding_sec_ques_city_dad' },
  ],
        selectedOption: null,
        selectedOption2: null,
      },
      mutations: {
        setOptions(state, options) {
          state.options = options;
        },
        setSelectedOption(state, option) {
          state.selectedOption = option;
        },
        setSelectedOption2(state, option) {
          state.selectedOption2 = option;
        }
      },
      actions: {
        fetchOptions({ commit }) {
          const script = document.createElement('script');
          const callbackName = 'foo';
          
          // Define the callback function
          window[callbackName] = function(response) {
            const options = response.query.search.map(item => item.title);
            commit('setOptions', options);
          };

          // Set the JSONP URL
          const url = `https://en.wikipedia.org/w/api.php?action=query&format=json&list=search&srsearch=vue&origin=*&callback=${callbackName}`;
          
          // Set the script element's src to the JSONP URL
          script.src = url;
          
          // Append the script to the document
          document.body.appendChild(script);

          // Clean up the script and callback after execution
          script.onload = () => {
            document.body.removeChild(script);
            delete window[callbackName];
          };
          script.onerror = (error) => {
            console.error('Error fetching options:', error);
            document.body.removeChild(script);
            delete window[callbackName];
          };
        }
      }
    });

    // Vue Component
    Vue.component('dropdown-component', {
      template: `
        <div>
          <label for="wiki-select">Choose an article:</label>
          <select id="wiki-select" :value="selectedOption" @input="setSelectedOption($event.target.value)" ref="selectDropdown">
            <option v-for="option in options" :key="option.question" :value="option.question">{{ option.question }}</option>
          </select>
          <p>Selected option: {{ selectedOption }}</p>
          <label for="wiki-select2">Choose an article2:</label>
          <select id="wiki-select2" :value="selectedOption2" @input="setSelectedOption2($event.target.value)" ref="selectDropdown2">
            <option v-for="option in options" :key="option.question" :value="option.question">{{ option.question }}</option>
          </select>
          <p>Selected option2: {{ selectedOption2 }}</p>

        </div>
      `,
      computed: {
        ...Vuex.mapState(['options', 'selectedOption', 'selectedOption2']),
      },
      methods: {
        ...Vuex.mapMutations(['setSelectedOption','setSelectedOption2']),
        foo(selectedOption) {
          console.log('Selected option changed:', selectedOption);
        }
      },
      mounted() {
        //this.$store.dispatch('fetchOptions');
        this.$refs.selectDropdown.addEventListener('change', (event) => {
          this.foo(event.target.value);
        });
        this.$refs.selectDropdown2.addEventListener('change', (event) => {
          this.foo(event.target.value);
        });
      },
      beforeDestroy() {
        this.$refs.selectDropdown.removeEventListener('change', this.foo);
        this.$refs.selectDropdown2.removeEventListener('change', this.foo);
      }
    });

    // Vue Instance
    new Vue({
      el: '#app',
      store
    });
  </script>
</body>
</html>
```

## Vue3
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Vue 3 with Pinia and Axios</title>
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <script src="https://unpkg.com/pinia@2/dist/pinia.iife.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
</head>
<body>
  <div id="app">
    <dropdown-component></dropdown-component>
  </div>

  <script>
    const { createApp, ref, onMounted, defineComponent } = Vue;
    const { createPinia, defineStore } = Pinia;

    // Define the Pinia store
    const useStore = defineStore('main', {
      state: () => ({
        options: [],
        selectedOption: null
      }),
      actions: {
        fetchOptions() {
          const script = document.createElement('script');
          const callbackName = 'foo';
          
          // Define the callback function
          window[callbackName] = (response) => {
            this.options = response.query.search.map(item => item.title);
          };

          // Set the JSONP URL
          const url = `https://en.wikipedia.org/w/api.php?action=query&format=json&list=search&srsearch=vue&origin=*&callback=${callbackName}`;
          
          // Set the script element's src to the JSONP URL
          script.src = url;
          
          // Append the script to the document
          document.body.appendChild(script);

          // Clean up the script and callback after execution
          script.onload = () => {
            document.body.removeChild(script);
            delete window[callbackName];
          };
          script.onerror = (error) => {
            console.error('Error fetching options:', error);
            document.body.removeChild(script);
            delete window[callbackName];
          };
        }
      }
    });

    // Define the Vue component
    const DropdownComponent = defineComponent({
      template: `
        <div>
          <label for="wiki-select">Choose an article:</label>
          <select id="wiki-select" v-model="selectedOption" ref="selectDropdown">
            <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
          </select>
          <p>Selected option: {{ selectedOption }}</p>
        </div>
      `,
      setup() {
        const store = useStore();
        const selectDropdown = ref(null);

        // Define the foo method
        const foo = (selectedOption) => {
          console.log('Selected option changed:', selectedOption);
        };

        onMounted(() => {
          store.fetchOptions();
          selectDropdown.value.addEventListener('change', (event) => {
            foo(event.target.value);
          });
        });

        return {
          options: store.options,
          selectedOption: store.$state.selectedOption,
          selectDropdown
        };
      }
    });

    // Create the Vue app and Pinia store
    const app = createApp({
      components: {
        DropdownComponent
      }
    });

    const pinia = createPinia();
    app.use(pinia);
    app.mount('#app');
  </script>
</body>
</html>
```

## Nuxt
```
/*
Scope:
    publicRuntimeConfig: These configuration values are accessible on both the server and the client. This means any value defined here can be accessed and used in your client-side code.

    privateRuntimeConfig: These configuration values are only accessible on the server side. They are not exposed to the client, making them suitable for sensitive data that should not be exposed to the client.

Security:

    publicRuntimeConfig: Since values here are available on the client side, they should not contain sensitive information such as API keys or secrets.

    privateRuntimeConfig: Safe to store sensitive information as these values are only accessible on the server.

Access:

    publicRuntimeConfig: You can access these values using this.$config in your Vue components and context.$config in the Nuxt context.

    privateRuntimeConfig: These values are accessible in server-side code, such as server middleware, API routes, and server-side Vue components.
*/

import axios from 'axios';

export default async () => {
  const { data } = await axios.get('https://api.example.com/config');

  return {
    publicRuntimeConfig: {
      apiBase: process.env.API_BASE || data.apiBase,
    },
    privateRuntimeConfig: {
      apiSecret: process.env.API_SECRET || data.apiSecret,
    },
  };
};

```

## AngularJS
### Strict Equality to distinguish internal vs external strings
```
function isSafeString(s) {
    return s === Object(s);
}
```

```
+---------------------------+
| External Input (unsafe)   |
|   - primitives            |
+-------------+-------------+
              |
              v
      Monkeypatched Gate
      if (s === Object(s)) accept
      else reject
              |
              v
+---------------------------+
| Internal AngularJS Logic  |
|   - wrapped strings       |
|   - safe templates        |
+---------------------------+
```

## Vue.js
* Migration from AngularJS to Vue: https://www.slideshare.net/michailkuznetsov/vuejs-for-angular-developers
* Comparison of Redux and VueX:https://www.codementor.io/@petarvukasinovic/redux-vs-vuex-for-state-management-in-vue-js-n10yd7g2f
* Comparison of Vue and React: https://dev.to/dtinth/comment/pep0
* https://medium.com/@Pier/vue-js-the-good-the-meh-and-the-ugly-82800bbe6684
* https://codewithhugo.com/from-angularjs-to-vue.js-commonjs-and-jest/
* https://tpalmer75.github.io/AngularToVue/
* https://madewithvuejs.com/blog/vue-3-roundup
* https://dev.to/chenxeed/awesome-breaking-changes-in-vue-3-if-you-migrate-from-vue-2-3b98
* https://jsfiddle.net/szabi/davn5bbp/
* https://jsfiddle.net/thebigsurf/sewvqspq/
* https://jsfiddle.net/9fpuctnL/

## Vue3
### JSFiddle
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vue 3, Pinia, Axios, and Vue Router</title>
    <!-- Load Vue 3 via CDN -->
    <script src="https://unpkg.com/vue@next"></script>
    <!-- Load Vue Router via CDN -->
    <script src="https://unpkg.com/vue-router@next"></script>
    <!-- Load Pinia via CDN -->
    <script src="https://unpkg.com/pinia@next"></script>
    <!-- Load Axios via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
</head>
<body>
    <div id="app"></div>
    <!-- Your custom JavaScript -->
    <script type="module">
        // Create a Pinia store with a variable foo
        import { createPinia, defineStore } from 'https://unpkg.com/pinia@next';
        import { createRouter, createWebHistory } from 'https://unpkg.com/vue-router@next';
        import { createApp, ref } from 'https://unpkg.com/vue@next';

        const useStore = defineStore('main', {
            state: () => ({
                foo: 'Hello from Pinia store!'
            })
        });

        // Composition API hook with a variable bar
        function useBar() {
            const bar = ref('Hello from Composition API hook!');
            return { bar };
        }

        // Define Vue components
        const HomeComponent = {
            template: '<div>Home Component</div>'
        };
        
        const AboutComponent = {
            template: '<div>About Component</div>'
        };

        // Set up Vue Router
        const routes = [
            { path: '/', component: HomeComponent },
            { path: '/about', component: AboutComponent }
        ];
        
        const router = createRouter({
            history: createWebHistory(),
            routes
        });

        // Create Vue app
        const app = createApp({
            setup() {
                const store = useStore();
                const { bar } = useBar();

                return { store, bar };
            },
            template: `
                <div>
                    <nav>
                        <router-link to="/">Home</router-link>
                        <router-link to="/about">About</router-link>
                    </nav>
                    <router-view></router-view>
                    <h1>{{ store.foo }}</h1>
                    <h1>{{ bar }}</h1>
                </div>
            `
        });

        // Use Pinia and Router
        app.use(createPinia());
        app.use(router);

        // Mount app
        app.mount('#app');
    </script>
</body>
</html>
```

## Vue2
### JSFiddle
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vue 2, Vue Router, Vuex, and Axios</title>
    <!-- Load Vue 2 via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/vue@2"></script>
    <!-- Load Vue Router via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/vue-router@3"></script>
    <!-- Load Vuex via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/vuex@3"></script>
    <!-- Load Axios via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
</head>
<body>
    <div id="app"></div>
    <!-- Your custom JavaScript -->
    <script>
        // Create a Vuex store
        const store = new Vuex.Store({
            state: {
                foo: 'Hello from Vuex store!'
            },
            mutations: {
                setFoo(state, newFoo) {
                    state.foo = newFoo;
                }
            },
            actions: {
                fetchFoo({ commit }) {
                    axios.get('https://jsonplaceholder.typicode.com/posts/1')
                        .then(response => {
                            commit('setFoo', response.data.title);
                        });
                }
            }
        });

        // Define Vue components
        const HomeComponent = {
            template: '<div>Home Component</div>'
        };
        
        const AboutComponent = {
            template: '<div>About Component</div>'
        };

        // Set up Vue Router
        const routes = [
            { path: '/', component: HomeComponent },
            { path: '/about', component: AboutComponent }
        ];
        
        const router = new VueRouter({
            routes
        });

        // Create Vue app
        new Vue({
            el: '#app',
            store,
            router,
            data() {
                return {
                    bar: 'Hello from Composition API hook!'
                };
            },
            template: `
                <div>
                    <nav>
                        <router-link to="/">Home</router-link>
                        <router-link to="/about">About</router-link>
                    </nav>
                    <router-view></router-view>
                    <h1>{{ $store.state.foo }}</h1>
                    <h1>{{ bar }}</h1>
                </div>
            `,
            created() {
                this.$store.dispatch('fetchFoo');
            }
        });
    </script>
</body>
</html>
```

### Github Issue Details
```
documentation:
  - name: "GitHub Issue - Extract window.__NUXT__ to <script>"
    description: "Discusses how to extract `window.__NUXT__` to a `<script>` tag for SEO purposes."
    url: "https://github.com/nuxt/nuxt/issues/8548"
    
  - name: "GitHub Issue - Remove window.__NUXT__ once app initialises"
    description: "Discusses the use of `window.__NUXT__` for backward compatibility and its removal in future versions."
    url: "https://github.com/nuxt/nuxt/issues/25336"

  - name: "Nuxt Documentation - The Context"
    description: "Explains the context object, which includes `window.__NUXT__`."
    url: "https://v2.nuxt.com/docs/internals-glossary/context/"
```

## Migration Complexity
```
jQuery -> Vanilla JS          1/10
React -> Vanilla JS           3/10
Vue 3 -> Vanilla JS           4/10
Vue 2 -> Vanilla JS           5/10
Angular (2+) -> Vanilla JS    7/10
AngularJS 1.x -> Vanilla JS   10/10
```

## Anti-Migration
```
================================================================================
   DETERMINISTIC ZERO-BUILD STATIC ARCHITECTURE (GITHUB PAGES / NO BUNDLER)
   Unix Philosophy | Crockford Strategy | Armstrong Tactics | XSLT Portability
================================================================================

  [INGRESS] -> [UNIX PIPES: Pure Filters] -> [AIRLOCK] -> [SUPERVISED SINKS]
  (CSV/MD/     (Lodash / Luxon / Marked /    (DOMPurify   (jQuery / D3 / Leaflet
   PouchDB)     PapaParse / XML+XSLT)         / XHTML)     Three / DataTables /
                                                           Handlebars / GSAP /
                                                           JSZip)

  NOTE ON XSLT PORTABILITY: Because browsers began deprecating native client
  XSLT 1.0 engines in 2025-2026, author declarative XSLT 1.0/3.0 transforms
  over canonical XML/XHTML and execute via self-hosted SaxonJS when native
  XSLTProcessor is unavailable.

================================================================================
 1. CORE UTILITIES & DOM
================================================================================

+------------------------------------------------------------------------------+
| [01] jQuery (DOM & Events)                                                   |
+------------------------------------------------------------------------------+
| UNIX      : Thin I/O adapter reading user events at the edge and writing     |
|             finished DOM fragments; never stores application state.          |
| CROCKFORD : Seal selectors inside capability closures; forbid global         |
|             $('...') queries or mutating data-* attributes as state.         |
| ARMSTRONG : One mailbox per widget; abort superseded jqXHR requests and      |
|             flush animation queues via .stop(true, true) on new messages.    |
| XSLT      : Consume pre-transformed XHTML fragments directly via             |
|             .replaceChildren() or .empty().append() instead of string        |
|             concatenation.                                                   |
| SAFE ALLOW: .on(), .off(), .find(), .val(), .prop(), .attr(), .addClass(),   |
|             .removeClass(), .ajax()                                          |
| SAFE BAN  : .html(untrusted), .evalScripts(), $.extend(deep), legacy shims   |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [02] Lodash (Data Utilities)                                                 |
+------------------------------------------------------------------------------+
| UNIX      : Compose stateless array-to-array transformation pipes (_.flow)   |
|             rather than multi-purpose state mutators.                        |
| CROCKFORD : Freeze payloads at module boundaries (Object.freeze) and rely    |
|             strictly on explicitly sorted arrays -- never object key order.  |
| ARMSTRONG : Route rapid event streams through a single mailbox and call      |
|             .cancel() on _.debounce timers during supervisor restarts.       |
| XSLT      : Normalize flat records into deterministic XML-serializable tree  |
|             structures ({ tag, attrs, children }) with explicit sort keys.    |
| SAFE ALLOW: _.map, _.filter, _.reduce, _.sortBy, _.groupBy, _.cloneDeep,     |
|             _.get, _.debounce                                                |
| SAFE BAN  : _.merge, _.defaultsDeep (prototype pollution), _.template, _()   |
+------------------------------------------------------------------------------+

================================================================================
 2. VISUALIZATIONS, MAPS & 3D
================================================================================

+------------------------------------------------------------------------------+
| [03] D3.js (2D Charts & SVG)                                                 |
+------------------------------------------------------------------------------+
| UNIX      : Pure terminal renderer mapping sorted data streams into <svg>    |
|             elements with all aggregation performed upstream.                |
| CROCKFORD : Bind every join with an explicit identity key                    |
|             (.data(rows, d => d.id)) and deterministic initial coordinates.  |
| ARMSTRONG : Supervise each <svg> mount point so a layout or join fault wipes |
|             the node cleanly and respawns from the last good snapshot.       |
| XSLT      : Output standards-compliant standalone <svg xmlns="..."> trees    |
|             with explicit viewBox and inline attributes for non-JS XSLT.    |
| SAFE ALLOW: d3.select, scaleLinear/scaleBand/scaleUtc, axisBottom/axisLeft,  |
|             d3.line/area, .join()                                            |
| SAFE BAN  : Unseeded d3.forceSimulation, d3.event globals, .html() injection |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [04] Leaflet (Interactive Maps)                                              |
+------------------------------------------------------------------------------+
| UNIX      : Dedicated geographic sink consuming normalized GeoJSON streams   |
|             and emitting coordinate-selection events.                        |
| CROCKFORD : Wrap L.map() behind a frozen facade accepting declarative layer  |
|             payloads, hiding mutable map internals from sibling modules.     |
| ARMSTRONG : Tag GeoJSON fetches with monotonic reference IDs to drop stale   |
|             replies; send invalidateSize() messages on visibility changes.   |
| XSLT      : Transform GML/KML or custom XML waypoints into canonical RFC     |
|             7946 GeoJSON via XSLT before passing to Leaflet.                 |
| SAFE ALLOW: L.map, L.tileLayer, L.geoJSON, L.layerGroup, L.circleMarker      |
| SAFE BAN  : L.divIcon with raw HTML strings, preferCanvas: false on huge sets|
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [05] Three.js (3D WebGL)                                                     |
+------------------------------------------------------------------------------+
| UNIX      : Separate pure scene-graph state math from the disposable WebGL   |
|             frame-buffer sink.                                               |
| CROCKFORD : Advance motion strictly by bounded clock.getDelta() intervals    |
|             and a seeded PRNG rather than frame ticks or Math.random().      |
| ARMSTRONG : Supervise renderer to trap webglcontextlost, dispose geometries  |
|             and textures explicitly, and restart cleanly from initial state. |
| XSLT      : Drive scene manifests and camera/mesh hierarchies from           |
|             declarative X3D-style XML definitions transformed into JSON.     |
| SAFE ALLOW: BufferGeometry, MeshStandardMaterial, PerspectiveCamera,         |
|             WebGLRenderer, explicit .dispose() calls                         |
| SAFE BAN  : Legacy Geometry, Math.random(), unclamped rAF frame-step loops   |
+------------------------------------------------------------------------------+

================================================================================
 3. TABLES, TEMPLATING & ANIMATION
================================================================================

+------------------------------------------------------------------------------+
| [06] DataTables (Interactive Tables)                                         |
+------------------------------------------------------------------------------+
| UNIX      : Interactive tabular sink driven by explicit raw data columns     |
|             rather than scraped HTML text.                                   |
| CROCKFORD : Separate raw numeric values from formatted display strings using |
|             orthogonal data objects to prevent locale coercion.              |
| ARMSTRONG : Run one persistent table worker processing serialized            |
|             .clear().rows.add(data).draw() messages; never re-instantiate.   |
| XSLT      : Render accessible semantic <table><thead><tbody> markup via XSLT |
|             as a progressive-enhancement baseline before attaching DT.       |
| SAFE ALLOW: Client-side array data, explicit columns, order, deferRender:true|
| SAFE BAN  : ajax string URLs with eval callbacks, unsanitized HTML renderers |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [07] Handlebars.js (HTML Templating)                                         |
+------------------------------------------------------------------------------+
| UNIX      : Pure text filter (JSON in -> HTML string out) with zero side     |
|             effects or network calls.                                        |
| CROCKFORD : Register pure, stateless helpers once at boot and freeze the     |
|             helper registry so templates cannot read outer scope.            |
| ARMSTRONG : Render strictly from immutable message payloads                  |
|             ({{#each sortedArray}}) so output is deterministic.              |
| XSLT      : Mirror Handlebars templates with equivalent XSLT 1.0             |
|             <xsl:template> stylesheets over XML equivalents for portability. |
| SAFE ALLOW: {{escapedVar}}, {{#each}}, {{#if}}, pure helpers with            |
|             { strict: true, noEscape: false }                                |
| SAFE BAN  : Triple-stash {{{rawHtml}}}, Handlebars.SafeString, proto access  |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [08] GSAP (Timeline & SVG Animation)                                         |
+------------------------------------------------------------------------------+
| UNIX      : Transient visual decorator strictly decoupled from application   |
|             state transitions.                                               |
| CROCKFORD : Bind tweens only to explicit element references measured after   |
|             document.fonts.ready resolves; ban global selector strings.      |
| ARMSTRONG : Enforce overwrite: "auto" (or gsap.killTweensOf) as a preemptive |
|             kill signal when new state messages arrive mid-flight.           |
| XSLT      : Target SMIL-compatible SVG attributes (transform, opacity,       |
|             stroke-dashoffset) generated by XSLT for valid XML fallbacks.    |
| SAFE ALLOW: gsap.to(), gsap.fromTo(), gsap.timeline(), gsap.killTweensOf()   |
| SAFE BAN  : gsap.set() as persistent CSS state, onComplete mutating state    |
+------------------------------------------------------------------------------+

================================================================================
 4. DATA PARSING, DATES & CONTENT
================================================================================

+------------------------------------------------------------------------------+
| [09] Papa Parse (CSV Parsing)                                                |
+------------------------------------------------------------------------------+
| UNIX      : Ingress filter at the pipeline edge                              |
|             (raw CSV text -> validated JSON record stream).                  |
| CROCKFORD : Disable dynamicTyping to avoid loose type coercion traps; pass   |
|             raw strings through an explicit schema validator.                |
| ARMSTRONG : Execute parsing as a supervised async task with explicit timeout |
|             and reference token, discarding stale completions.               |
| XSLT      : Emit rows into a canonical <dataset><row><col name="..."> XML    |
|             wrapper when downstream XSLT reporting or SVG output is needed.  |
| SAFE ALLOW: Papa.parse(csv, { header: true, dynamicTyping: false,            |
|             skipEmptyLines: true })                                          |
| SAFE BAN  : dynamicTyping: true, worker: true (blob-URL CSP failures)        |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [10] Luxon (Date & Time)                                                     |
+------------------------------------------------------------------------------+
| UNIX      : Normalize all temporal inputs into canonical ISO-8601 UTC strings|
|             at ingress; format to local display strings only at UI edge.     |
| CROCKFORD : Ban ambient OS timezones by requiring { zone: "utc" } or an      |
|             explicit IANA zone inside a pure wrapper.                        |
| ARMSTRONG : Pass immutable UTC strings across all inter-module messages so   |
|             timestamps remain invariant across worker boundaries.            |
| XSLT      : Store and exchange timestamps strictly as ISO-8601               |
|             YYYY-MM-DDTHH:mm:ssZ (xs:dateTime) for native XSLT 1.0 sorting.  |
| SAFE ALLOW: DateTime.fromISO(..., { zone: "utc" }), fromFormat, .toISO(),    |
|             .toFormat()                                                      |
| SAFE BAN  : DateTime.now() inside pure domain logic, ambient local zones     |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [11] Marked (Markdown Rendering)                                             |
+------------------------------------------------------------------------------+
| UNIX      : Stateless stdin-to-stdout text filter                            |
|             (Markdown string -> raw HTML string) piped into DOMPurify.       |
| CROCKFORD : Instantiate isolated new marked.Marked(options) parsers with     |
|             frozen options instead of mutating the global marked singleton.  |
| ARMSTRONG : Normalize \r\n to \n upstream before parsing, letting malformed  |
|             input fail fast to a clean fallback banner.                      |
| XSLT      : Enforce CommonMark/XHTML-compliant tag output (<br />, <hr />)   |
|             so rendered markup parses as well-formed XML via DOMParser.      |
| SAFE ALLOW: Isolated marked.parse(src, { async: false, gfm: true }) -> Purify|
| SAFE BAN  : marked.use() global mutation, direct .innerHTML assignment       |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [12] DOMPurify (HTML Sanitization)                                           |
+------------------------------------------------------------------------------+
| UNIX      : Mandatory security filter between every untrusted text generator |
|             and every DOM sink.                                              |
| CROCKFORD : Forbid global addHook mutations and return DOM fragments         |
|             ({ RETURN_DOM_FRAGMENT: true }) to avoid .innerHTML re-parsing.  |
| ARMSTRONG : Run sanitization as an atomic airlock step that drops malformed  |
|             markup before any UI worker touches the DOM.                     |
| XSLT      : Sanitize into well-formed XHTML                                  |
|             ({ PARSER_MEDIA_TYPE: "application/xhtml+xml" }) for XSLT input. |
| SAFE ALLOW: DOMPurify.sanitize(dirty, { USE_PROFILES: { html: true },        |
|             RETURN_DOM_FRAGMENT: true })                                     |
| SAFE BAN  : ADD_TAGS: ["script","iframe","object"], FORCE_BODY, sticky hooks |
+------------------------------------------------------------------------------+

================================================================================
 5. STORAGE & FILE EXPORT
================================================================================

+------------------------------------------------------------------------------+
| [13] PouchDB (Client-Side Storage)                                           |
+------------------------------------------------------------------------------+
| UNIX      : Append-only event/document log at the persistence boundary       |
|             rather than a shared global object cache.                        |
| CROCKFORD : Seal DB behind a capability module validating schemas and        |
|             enforcing explicit sort and limit bounds on every query.         |
| ARMSTRONG : Serialize mutations per _id through a dedicated mailbox queue to |
|             eliminate 409 _rev write races, with auto_compaction: true.      |
| XSLT      : Export document collections as deterministic                     |
|             <collection><doc id="..." rev="..."> XML snapshots for XSLT.     |
| SAFE ALLOW: new PouchDB(name, { auto_compaction: true }), .get(), .put(),    |
|             .allDocs({ include_docs: true }), bounded .find()                |
| SAFE BAN  : Unbounded .find(), eval map/reduce design docs, unqueued .put()  |
+------------------------------------------------------------------------------+

+------------------------------------------------------------------------------+
| [14] JSZip (Client-Side File Export)                                         |
+------------------------------------------------------------------------------+
| UNIX      : Pure batch packager at the end of a pipeline                     |
|             (sorted (path, bytes) stream -> deterministic .zip blob).        |
| CROCKFORD : Assemble archives from sorted (path, immutableBuffer) pairs      |
|             using fixed date: new Date(0) for bit-for-bit reproducibility.   |
| ARMSTRONG : Resolve all upstream asset fetches via Promise.all with explicit |
|             timeouts before spawning zip worker; fail cleanly on hang.       |
| XSLT      : Bundle raw XML datasets alongside .xsl stylesheets and           |
|             pre-rendered XHTML/SVG outputs for self-contained offline use.   |
| SAFE ALLOW: new JSZip(), zip.file(cleanPath, uint8, { date: new Date(0) }),  |
|             zip.generateAsync({ type: "blob", compression: "DEFLATE" })      |
| SAFE BAN  : Unsanitized ../ zip-slip paths, loadAsync() without size caps    |
+------------------------------------------------------------------------------+
```

## Window Object Keys
### Framework Specific Object Literals:

| Framework       | Window Object Key(s)           |
|-----------------|--------------------------------|
| **Nuxt**        | `__nuxt__`                     |
| **Vue 2**       | `Vue`, `Vuex`                  |
| **Vue 3**       | `Vue`, `Vuex`                  |
| **Angular.js**  | `$window`                      |
| **Angular**     | `$window`, `ng`, `ngCore`      |
| **Ember**       | `Em`, `Ember`                  |
| **Svelte**      | `svelte`, `Svelte`             |
| **Solid.js**    | `solid`                        |
| **Mithril.js**  | `m`, `Mithril`                 |
| **Backbone.js** | `Backbone`, `_`, `$`           |

## Backbone Modernization
* https://medium.com/@noel.benji/crafting-unique-frontend-experiences-with-customized-backbone-js-components-1d7b59a1d2e0
* https://www.youtube.com/watch?v=i2cFKZY0tL8
* https://www.reddit.com/r/webdev/comments/1e30lod/is_there_a_problem_in_still_using_backbonejs/


## Modals
### Bootstrap
| Accessibility Requirement | Bootstrap Support | Compliance Gap | Solution for WCAG Compliance |
|--------------------------|------------------|---------------|------------------------------|
| **Keyboard Navigation** | ✅ Basic support | ⚠️ Needs manual trapping | Ensure focus remains inside modal, preventing tabbing to background elements. |
| **ARIA Attributes** | ✅ Implemented | ✅ Fully compliant | No gaps—Bootstrap correctly uses `role="dialog"` and `aria-labelledby`. |
| **Focus Management** | ⚠️ Partial | ⚠️ Missing restoration | Restore focus to the triggering element after modal closes. |
| **Color Contrast** | ⚠️ May vary by theme | ⚠️ Not always WCAG 2.1-compliant | Ensure contrast ratio meets **4.5:1** for text and **3:1** for UI components. |
| **Screen Reader Support** | ✅ Supported | ⚠️ Labeling improvement needed | Ensure descriptive labeling via `aria-describedby` for better context. |
| **Esc Key Behavior** | ✅ Works by default | ✅ Fully compliant | No gaps—Bootstrap allows users to close the modal via Esc. |
| **Resizable Text Support** | ⚠️ Depends on CSS | ⚠️ May cause layout issues | Use relative units (`em`, `rem`) instead of fixed pixel sizes to support text resizing. |

### Nuxt UI
| Accessibility Requirement | Nuxt UI Support | Compliance Gap | Solution for WCAG Compliance |
|--------------------------|----------------|---------------|------------------------------|
| **Keyboard Navigation** | ✅ Basic support | ⚠️ Needs manual trapping | Ensure focus remains inside modal, preventing tabbing to background elements. |
| **ARIA Attributes** | ✅ Implemented | ✅ Fully compliant | No gaps—Nuxt UI correctly uses `role="dialog"` and `aria-labelledby`. |
| **Focus Management** | ⚠️ Partial | ⚠️ Missing restoration | Restore focus to the triggering element after modal closes. |
| **Color Contrast** | ⚠️ May vary by theme | ⚠️ Not always WCAG 2.1-compliant | Ensure contrast ratio meets **4.5:1** for text and **3:1** for UI components. |
| **Screen Reader Support** | ✅ Supported | ⚠️ Labeling improvement needed | Ensure descriptive labeling via `aria-describedby` for better screen reader support. |
| **Esc Key Behavior** | ✅ Works by default | ✅ Fully compliant | No gaps—Nuxt UI allows users to close the modal via Esc. |
| **Resizable Text Support** | ⚠️ Depends on CSS | ⚠️ May cause layout issues | Use relative units (`em`, `rem`) instead of fixed pixel sizes to support text resizing. |
| **Hash-Based Routing** | ⚠️ Limited | ⚠️ Requires manual integration | Implement Vue Router hooks to update the URL when modals open/close. |

### Buefy

| Accessibility Requirement | Buefy Support | Compliance Gap | Solution for WCAG Compliance |
|--------------------------|--------------|---------------|------------------------------|
| **Keyboard Navigation** | ✅ Basic support | ⚠️ Needs manual trapping | Ensure focus remains inside modal, preventing tabbing to background elements. |
| **ARIA Attributes** | ✅ Implemented | ✅ Fully compliant | No gaps—Buefy correctly uses `role="dialog"` and `aria-labelledby`. |
| **Focus Management** | ⚠️ Partial | ⚠️ Missing restoration | Restore focus to the triggering element after modal closes. |
| **Color Contrast** | ⚠️ May vary by theme | ⚠️ Not always WCAG 2.1-compliant | Ensure contrast ratio meets **4.5:1** for text and **3:1** for UI components. |
| **Screen Reader Support** | ✅ Supported | ⚠️ Labeling improvement needed | Ensure descriptive labeling via `aria-describedby` for better screen reader support. |
| **Esc Key Behavior** | ✅ Works by default | ✅ Fully compliant | No gaps—Buefy allows users to close the modal via Esc. |
| **Resizable Text Support** | ⚠️ Depends on CSS | ⚠️ May cause layout issues | Use relative units (`em`, `rem`) instead of fixed pixel sizes to support text resizing. |
| **Hash-Based Routing** | ❌ Not built-in | ⚠️ Requires manual integration | Implement Vue Router hooks to update the URL when modals open/close. |

## Universal AJAX
* https://telefunc.com/
* https://ff.effector.dev/roadmap.html
* https://www.npmjs.com/package/superagent

## Universal Routers

| Library       | First Release Date | Latest Release Date | Author    | License | GitHub Stars | GitHub URL                                             | NPM URL                                                         |
|---------------|--------------------|---------------------|-----------|---------|--------------|--------------------------------------------------------|-----------------------------------------------------------------|
| Remix Router  | 2019-10-25         | 2023-07-15          | remix‑run | MIT     | 55k          | [GitHub](https://github.com/remix-run/react-router)     | [npm](https://www.npmjs.com/package/@remix-run/router)          |
| Navigo        | 2013-05-14         | 2021-04-01          | krasimir  | MIT     | 2.8k         | [GitHub](https://github.com/krasimir/navigo)           | [npm](https://www.npmjs.com/package/navigo)                     |

## DOM Wrappers
```
event_bubbling_issues:
  Ember:
    - description: "Event bubbling issues with components not propagating events as expected."
      url: https://stackoverflow.com/questions/19776520/bubble-up-events-from-ember-component
    - description: "Stopping bubbling/propagation in Ember 2.x causing unexpected behavior."
      url: https://stackoverflow.com/questions/48713114/stopping-bubbling-propagation-in-ember-2-x
    - description: "Inner actions bubbling to outer link-to helpers unexpectedly."
      url: https://stackoverflow.com/questions/35157428/how-to-stop-the-inner-action-from-bubbling-to-the-outer-link-to-helper
    - description: "View events bubbling to actions in Ember."
      url: https://github.com/emberjs/ember.js/issues/10040

  Vue2:
    - description: "Custom events not bubbling naturally in Vue 2."
      url: https://stackoverflow.com/questions/41993508/vuejs-bubbling-custom-events
    - description: "Preventing event bubbling in Vue 2 using modifiers like `.stop`."
      url: https://stackoverflow.com/questions/48798216/prevent-event-bubbling-in-vue
    - description: "Challenges with bubbling events on component chains."
      url: https://stackoverflow.com/questions/42029150/how-to-bubble-events-on-a-component-subcomponent-chain-with-vue-js-2

  Vue3:
    - description: "Custom events do not propagate up the component chain by default."
      url: https://stackoverflow.com/questions/64613446/do-custom-events-propagate-up-the-component-chain-in-vue-3
    - description: "Issues with event bubbling in SVG elements within Vue 3 components."
      url: https://www.devgem.io/posts/handling-click-events-in-vue-3-solving-svg-click-event-bubbling
    - description: "Opt-in event bubbling discussion for Vue 3."
      url: https://github.com/vuejs/rfcs/discussions/581

  Svelte:
    - description: "Event bubbling issues with wrong order of event handling."
      url: https://github.com/sveltejs/svelte/issues/14787
    - description: "Event bubbling not working as expected in nested components."
      url: https://github.com/sveltejs/svelte/issues/149
    - description: "Event bubbling order issues in Svelte 5."
      url: https://github.com/sveltejs/svelte/issues/14786

  Solid.js:
    - description: "stopPropagation on parent elements affecting child event handling."
      url: https://github.com/solidjs/solid/issues/1278
    - description: "Event delegation and bubbling behavior in Solid.js."
      url: https://docs.solidjs.com/reference/jsx-attributes/on_
    - description: "Event handlers and bubbling behavior in Solid.js."
      url: https://docs.solidjs.com/concepts/components/event-handlers

  Lit.js:
    - description: "LitElement prevents event bubbling on polyfilled browsers."
      url: https://github.com/lit/lit-element/issues/658
    - description: "Change events not bubbling outside Shadow DOM in Lit."
      url: https://github.com/lit/lit-element/issues/922
    - description: "Declarative event listeners and bubbling in Lit."
      url: https://lit.dev/docs/components/events/
```

## Wordpress Events
* wp-polyfill   earliest, universal dep        earliest
* wp-dom-ready  utility, depth 1               early but unrelated to listeners
* wp-element    script tag layer               DEFAULT (clear intent, always present)
* wp-block-editor / wp-editor                  too late to override script tags
* wp-edit-post (+bootstrap) = MOUNT            never anchor here

### Earliest handles (load first on Block Editor screens)

- **wp-polyfill** — Registered by WordPress core in `wp-includes/script-loader.php`
  (`wp_default_packages_scripts`). No standalone package page; documented via the core
  script registration and the Block Editor Handbook "Packages" reference.
- **wp-dom-ready** — The `@wordpress/dom-ready` package. Documented on npm and in the
  Block Editor Handbook → Package Reference.
- **wp-hooks** — The `@wordpress/hooks` package. Documented on npm and in the Block
  Editor Handbook → Package Reference.

### Near-universal handles (present across most of wp-admin)

- **jquery-core** — The raw jQuery library, registered in core's default scripts
  (`wp_default_scripts`, `wp-includes/script-loader.php`). API documented at
  api.jquery.com; the handle is listed in the WordPress "Default Scripts Included and
  Registered by WordPress" table (wp_enqueue_script reference / Plugin Handbook).
- **jquery** — Meta-handle depending on `jquery-core` + `jquery-migrate`. Same core
  default-scripts registration and "Default Scripts" table.
- **underscore** — Underscore.js library (docs at underscorejs.org); registered in
  core's default scripts and listed in the "Default Scripts" table.
- **lodash** — Lodash library (docs at lodash.com); registered in core's default
  scripts and listed in the "Default Scripts" table.
- **utils** — Core `wp-includes/js/utils.js`. Documented only via the core source and
  the "Default Scripts" table (no external API page).
- **common** — Core `wp-admin/js/common.js`. Documented via the core source and the
  "Default Scripts" table; enqueued on standard admin screens.

## DOM Events
```
<!-- Vue 1-->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Vue 1 Select Binding with v-bind</title>
  <script src="https://cdn.jsdelivr.net/vue/1.0.28/vue.min.js"></script>
</head>
<body>
  <div id="app">
    <select :value="selectedOption" @change="updateSelectedOption($event)">
      <option v-for="option in options" :value="option">{{ option }}</option>
    </select>
    <p>Selected option: {{ selectedOption }}</p>
  </div>

  <script>
    new Vue({
      el: '#app',
      data: {
        options: ['Option 1', 'Option 2', 'Option 3'],
        selectedOption: ''
      },
      methods: {
        updateSelectedOption(event) {
          this.selectedOption = event.target.value;
        }
      }
    });
  </script>
</body>
</html>
```

```
<!-- Vue2 -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Vue 2 Select Binding</title>
  <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
</head>
<body>
  <div id="app">
    <select v-model="selectedOption" ref="selectElement">
      <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
    </select>
    <p>Selected option: {{ selectedOption }}</p>
  </div>

  <script>
    new Vue({
      el: '#app',
      data: {
        options: ['Option 1', 'Option 2', 'Option 3'],
        selectedOption: ''
      },
      mounted() {
        this.$refs.selectElement.addEventListener('input', this.onInputChange);
      },
      methods: {
        onInputChange(event) {
          this.selectedOption = event.target.value;
        }
      }
    });
  </script>
</body>
</html>
```

```
<!--Options API-->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Vue 3 Select Binding</title>
  <script src="https://unpkg.com/vue@next"></script>
</head>
<body>
  <div id="app">
    <select v-model="selectedOption" ref="selectElement">
      <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
    </select>
    <p>Selected option: {{ selectedOption }}</p>
  </div>

  <script>
    const app = Vue.createApp({
      data() {
        return {
          options: ['Option 1', 'Option 2', 'Option 3'],
          selectedOption: ''
        };
      },
      mounted() {
        this.$refs.selectElement.addEventListener('input', this.onInputChange);
      },
      methods: {
        onInputChange(event) {
          this.selectedOption = event.target.value;
        }
      }
    }).mount('#app');
  </script>
</body>
</html>
```

```
<!-- jQuery -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>jQuery Select Binding</title>
  <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
  <select id="selectElement">
    <option value="Option 1">Option 1</option>
    <option value="Option 2">Option 2</option>
    <option value="Option 3">Option 3</option>
  </select>
  <p id="selectedOption">Selected option: </p>

  <script>
    $(document).ready(function() {
      $('#selectElement').on('input', function() {
        $('#selectedOption').text('Selected option: ' + $(this).val());
      });
    });
  </script>
</body>
</html>
```

```
<!--Composition API-->
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Vue 3 Select Binding (Composition API)</title>
  <script src="https://unpkg.com/vue@next"></script>
</head>
<body>
  <div id="app">
    <select ref="selectElement">
      <option v-for="option in options" :key="option" :value="option">{{ option }}</option>
    </select>
    <p>Selected option: {{ selectedOption }}</p>
  </div>

  <script>
    const { ref, onMounted } = Vue;

    const app = Vue.createApp({
      setup() {
        const options = ref(['Option 1', 'Option 2', 'Option 3']);
        const selectedOption = ref('');
        const selectElement = ref(null);

        onMounted(() => {
          selectElement.value.addEventListener('input', onInputChange);
        });

        const onInputChange = (event) => {
          selectedOption.value = event.target.value;
        };

        return { options, selectedOption, selectElement };
      }
    }).mount('#app');
  </script>
</body>
</html>
```
## URLSearchParams Method Definition and Test
### jQuery
#### Plain JS
```
function getQueryParam(key) {
    const urlParams = new URLSearchParams(window.location.search);
    return urlParams.get(key);
}
```
#### jQuery Usage
```
$(document).ready(function() {
    // Store the function object
    $(document).data('getQueryParam', getQueryParam);

    // Retrieve and use the function
    const getQueryParam = $(document).data('getQueryParam');
    const value = getQueryParam('foo');
    
    // Assert the query parameter
    if (value === 'bar') {
        console.log("The query parameter 'foo' has the value 'bar'");
    } else {
        console.log("The query parameter 'foo' does not have the value 'bar'");
    }
});
```
#### JQuery QUnit Test
```
QUnit.test("Query string contains key 'foo' with value 'bar'", function(assert) { 
    const getQueryParam = $(document).data('getQueryParam'); 
    const value = getQueryParam('foo'); 
    assert.equal(value, 'bar', "The query parameter 'foo' should have the value 'bar'"); });
```

### Angular
#### Angular Service
```
// query-params.service.ts
import { Injectable } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Injectable({
  providedIn: 'root',
})
export class QueryParamsService {
  constructor(private route: ActivatedRoute) {}

  getQueryParam(key: string): string | null {
    return this.route.snapshot.queryParamMap.get(key);
  }
}
```
#### Jest Test
```
// query-params.service.spec.ts
import { Injector } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { QueryParamsService } from './query-params.service';

describe('QueryParamsService', () => {
  let injector: Injector;
  let service: QueryParamsService;

  beforeEach(() => {
    injector = Injector.create({
      providers: [
        QueryParamsService,
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              queryParamMap: {
                get: (key: string) => (key === 'foo' ? 'bar' : null),
              },
            },
          },
        },
      ],
    });
    service = injector.get(QueryParamsService);
  });

  it("should have query parameter 'foo' with value 'bar'", () => {
    const value = service.getQueryParam('foo');
    expect(value).toBe('bar');
  });
});
```

## Java to Python
```
Python Feature Set
        │
        ├── contextvars
        │       │
        │       ├── Java ThreadLocal   (classic per-thread context)
        │       │
        │       └── Java ScopedValue   (Java 21+, structured concurrency context)
        │
        ├── generic built-in types
        │       │
        │       └── Java Generics
        │              (List<T>, Map<K,V>, compile-time type parameters)
        │
        └── structural pattern matching
                │
                ├── Java instanceof pattern matching
                │       (if (x instanceof String s) ...)
                │
                ├── Java switch pattern matching
                │       (case String s -> ...)
                │
                └── Java record patterns
                        (case Point(int x, int y) -> ...)
```

## Idempotency Keys
* https://docs.stripe.com/api/idempotent_requests?ref=...&lang=python

## React to Vue
* https://dev.to/nikhilverma/switching-from-react-to-vue-heres-what-to-expect-5i8

## Porting joda-time to pyoda-time

https://github.com/JodaOrg/joda-time/blob/main/src/test/java/org/joda/time/TestMinutes.java

https://github.com/chrisimcevoy/pyoda-time/tree/main/tests

## Python Mapping for Vue2 to Vue3
```
import os

# Mapping of Vue 2 syntax to Vue 3 syntax
migration_dict = {
    'data() {': 'setup() {\n    const state = reactive({\n',
    'methods: {': 'methods = {\n',
    'this.': 'state.',
    '};\n  },': '};\n\n    return { ...toRefs(state), ...methods };\n  }',
    'export default {': 'import { reactive, toRefs } from \'vue\';\n\nexport default {'
}

def migrate_vue2_to_vue3(file_path):
    with open(file_path, 'r', encoding='utf-8') as file:
        vue2_content = file.read()

    vue3_content = vue2_content
    for vue2_syntax, vue3_syntax in migration_dict.items():
        vue3_content = vue3_content.replace(vue2_syntax, vue3_syntax)

    vue3_content = f"<template>\n" + \
                   vue3_content.split('<template>')[1].split('</template>')[0] + \
                   f"\n</template>\n" + \
                   f"<script>\n" + \
                   vue3_content.split('<script>')[1].split('</script>')[0] + \
                   f"\n</script>\n" + \
                   f"<style scoped>" + \
                   vue3_content.split('<style scoped>')[1].split('</style>')[0] + \
                   f"</style>"

    output_file_path = os.path.join(os.path.dirname(file_path), 'Counter-vue3.vue')
    with open(output_file_path, 'w', encoding='utf-8') as file:
        file.write(vue3_content)

    print(f"Migrated component saved to: {output_file_path}")

# Usage Example
file_path = os.path.join(os.getcwd(), 'Counter.vue')
migrate_vue2_to_vue3(file_path)
```

## Test Util and <select> elements
### Component
```
// components/SelectComponent.vue
<template>
  <div>
    <label for="country">Choose a country:</label>
    <select id="country" v-model="selectedCountry">
      <option value="US">United States</option>
      <option value="CA">Canada</option>
      <option value="MX">Mexico</option>
    </select>
    <p>Selected country: {{ selectedCountry }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      selectedCountry: 'US',
    };
  },
};
</script>

<style scoped>
select {
  margin-top: 10px;
}
</style>
```

### Test File
```
// tests/unit/SelectComponent.spec.js
import { mount } from '@vue/test-utils';
import SelectComponent from '@/components/SelectComponent.vue';

describe('SelectComponent', () => {
  test('selects a country', async () => {
    const wrapper = mount(SelectComponent);

    // Find the select element
    const select = wrapper.find('select');

    // Simulate changing the select value
    await select.setValue('CA');

    // Assert the selected country is updated
    expect(wrapper.vm.selectedCountry).toBe('CA');
    expect(wrapper.find('p').text()).toBe('Selected country: CA');
  });
});
```

## Actor Model APIs
| Framework | Actor Model Support | Templating Support | TypeScript Required | TypeScript Optional | Runs via CDN | GitHub URL |
|-----------|----------------------|---------------------|----------------------|----------------------|---------------|-------------|
| Hyperapp | yes | yes (JSX templating) | no | yes | yes | https://github.com/jorgebucaran/hyperapp |
| Cycle.js | yes | yes (JSX or hyperscript) | no | yes | yes | https://github.com/cyclejs/cyclejs |
| XState | yes (actors, spawn, messaging) | yes (Svelte, Vue, vanilla DOM) | no | yes | yes | https://github.com/statelyai/xstate |

## Cookie Wrapper APIs
| **Framework**     | **Cookie API**                | **Last Release Date** | **Author**                     | **Documentation**                                                                                                         | **Notable Forks**                                                                 |
|--------------------|-------------------------------|------------------------|---------------------------------|---------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| AngularJS         | `$cookies` service            | April 7, 2022         | Miško Hevery (Google)          | [AngularJS Cookie API](https://docs.angularjs.org/api/ngCookies/service/$cookies)                                        | -                                                                                 |
| Dojo Toolkit      | `dojo/cookie` module          | January 20, 2021      | Alex Russell, Dylan Schiemann  | [Dojo Cookie API](https://dojotoolkit.org/api/?qs=1.10/dojo/cookie)                                                      | -                                                                                 |
| Ext JS (Sencha)   | `Ext.util.Cookies` class      | May 21, 2024          | Jack Slocum                    | [Ext JS Cookie API](https://docs.sencha.com/extjs/7.3.0/modern/Ext.util.Cookies.html)                                     | [bjornharrtell/extjs](https://github.com/bjornharrtell/extjs)                                                         |
| YUI               | `YAHOO.util.Cookie` utility   | September 2014        | Yahoo!                         | [YUI Cookie API](https://www.cse.iitb.ac.in/~cs387/yui/docs/module_cookie.html)                                           | [yui/yui3](https://github.com/yui/yui3), [yuiphp/yui](https://github.com/yuiphp/yui)                                   |
| SproutCore        | `SC.Cookie` class             | February 2, 2015      | Charles Jolley (Sproutit, Apple Inc.) | [SproutCore Cookie API](https://docs.sproutcore.com/symbols/SC.Cookie.html)                                              | -                                                                                 |
| MooTools          | `Cookie` utility             | July 18, 2008         | Valerio Proietti               | [MooTools Cookie API](https://mootools.net/core/docs/1.6.0/Utilities/Cookie)                                             | -                                                                                 |
| AlloyUI           | `A.Cookie` utility           | October 2015          | Liferay                        | [AlloyUI Cookie API](https://alloyui.com/api/)                                                                           | -                                                                                 |
| Apache Royale     | LSO (Local Shared Objects)    | Ongoing               | Apache Software Foundation     | [Apache Royale LSO Documentation](https://apache.github.io/royale-docs/working-with-data/loading-external-data/localsharedobject) | -                                                                                 |


## Window and Navigator Events
### SolidJS
```
import { createSignal, createEffect, onCleanup } from "solid-js";

function App() {
  // Reactive signals for window width and online status
  const [windowWidth, setWindowWidth] = createSignal(window.innerWidth);
  const [isOnline, setIsOnline] = createSignal(navigator.onLine);

  // Named functions for handling events
  function handleResizeEvent(event) {
    setWindowWidth(window.innerWidth); // Using the window directly as it updates dynamically
  }

  function handleOnlineEvent(event) {
    setIsOnline(true);
  }

  function handleOfflineEvent(event) {
    setIsOnline(false);
  }

  // Effect for tracking window resize
  function trackWindowResize() {
    window.addEventListener("resize", handleResizeEvent);
    onCleanup(removeWindowResizeTracker);
  }

  function removeWindowResizeTracker() {
    window.removeEventListener("resize", handleResizeEvent);
  }

  createEffect(trackWindowResize);

  // Effect for tracking online status
  function trackOnlineStatus() {
    window.addEventListener("online", handleOnlineEvent);
    window.addEventListener("offline", handleOfflineEvent);
    onCleanup(removeOnlineStatusTracker);
  }

  function removeOnlineStatusTracker() {
    window.removeEventListener("online", handleOnlineEvent);
    window.removeEventListener("offline", handleOfflineEvent);
  }

  createEffect(trackOnlineStatus);

  return (
    <div>
      <h1>Fine-Grained Reactivity Example</h1>
      <p>Window width: {windowWidth()}px</p>
      <p>Status: {isOnline() ? "Online" : "Offline"}</p>
    </div>
  );
}

export default App;
```

## Template XSS
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Security Risks in Multiple Frameworks</title>
  <!-- Reference: https://differ.blog/p/fortifying-your-next-js-frontend-lessons-learned-in-a-world-730ada -->
  <!-- CDN Links for Frameworks -->
  <script src="https://cdn.jsdelivr.net/npm/react/umd/react.development.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/react-dom/umd/react-dom.development.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.2/angular.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/@angular/core@16.0.0/bundles/core.umd.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/svelte/compiler.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/solid-js/dist/solid.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/vue/3.2.37/vue.global.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/ember-source/dist/ember.prod.js"></script>
</head>
<body>
  <h1>Security Risks Demonstration</h1>

  <!-- React -->
  <div id="react"></div>
  <script>
    const ReactRoot = document.getElementById("react");
    const userInput = "<script>alert('React XSS')</script>";
    ReactDOM.render(
      React.createElement("div", null, userInput), // Vulnerable to XSS
      ReactRoot
    );
    // Related Issue: https://github.com/facebook/react/issues/3473
  </script>

  <!-- AngularJS -->
  <div ng-app>
    <div ng-bind-html="'<script>alert(`AngularJS XSS`)</script>'"></div>
    <!-- Related Issue: https://github.com/angular/angular.js/issues/1740 -->
  </div>

  <!-- Angular -->
  <script>
    // Angular setup and XSS example would require a full application bootstrap
    console.warn("Angular requires a full app bootstrap. Simulating here.");
    // Related Issue: https://angular.io/guide/security#security-contexts
  </script>

  <!-- Svelte -->
  <script>
    const svelteApp = document.createElement("div");
    document.body.appendChild(svelteApp);
    svelteApp.innerHTML = "<script>alert('Svelte XSS')</script>"; // Vulnerable
    // Related Issue: https://github.com/sveltejs/svelte/issues/3012
  </script>

  <!-- Solid.js -->
  <div id="solid"></div>
  <script>
    Solid.render(
      () => "<script>alert('Solid.js XSS')</script>", // Vulnerable
      document.getElementById("solid")
    );
    // Related Issue: https://github.com/solidjs/solid/issues/612
  </script>

  <!-- Vue 3 -->
  <div id="vue"></div>
  <script>
    const app = Vue.createApp({
      data() {
        return { content: "<script>alert('Vue 3 XSS')</script>" }; // Vulnerable
      },
      template: '<div v-html="content"></div>',
    });
    app.mount("#vue");
    // Related Issue: https://github.com/vuejs/core/issues/8985
  </script>

  <!-- Ember -->
  <div id="ember"></div>
  <script>
    const emberApp = document.createElement("div");
    emberApp.innerHTML = "<script>alert('Ember XSS')</script>"; // Vulnerable
    document.body.appendChild(emberApp);
    // Related Issue: https://github.com/emberjs/ember.js/issues/18755
  </script>
</body>
</html>
```

## window child objects

### React
* When React is included through a <script> tag, it attaches React and ReactDOM to the global window object.
  * You can directly access window.React and window.ReactDOM in the browser.
  * React's internal APIs (such as ReactElement.createElement, traverseAllChildren, or ReactComponent.unmount) are not exposed globally.
  * They remain hidden inside the bundled code.
* To experiment with monkeypatching in this setup, the general approach is:
  * Wait until window.React and window.ReactDOM are available.
  * Identify internal functions by inspecting the React source or build artifacts.
  * Attach those internals to a public namespace on window.React (for example, React.__INTERNALS).

## DOM ID to Store Mapping
### Pinia
#### Store
```
import { defineStore } from 'pinia';

export const useDataStore = defineStore('dataStore', {
  state: () => ({
    elementData: {}, // Acts like the `.data()` storage
  }),
  actions: {
    setData(id, key, value) {
      if (!this.elementData[id]) {
        this.elementData[id] = {};
      }
      this.elementData[id][key] = value;
    },
    getData(id, key) {
      return this.elementData[id]?.[key];
    },
    removeData(id, key) {
      if (this.elementData[id]) {
        delete this.elementData[id][key];
        // Cleanup if no more keys
        if (Object.keys(this.elementData[id]).length === 0) {
          delete this.elementData[id];
        }
      }
    },
  },
});
```

#### Vue Component
```
<template>
  <div id="myElement" @click="addData">Click me!</div>
  <div id="anotherElement" @click="getData">Check Data!</div>
</template>

<script>
import { useDataStore } from '@/stores/dataStore';

export default {
  setup() {
    const store = useDataStore();

    const addData = () => {
      // Simulates storing data on the DOM element
      store.setData('myElement', 'exampleKey', 'exampleValue');
    };

    const getData = () => {
      const value = store.getData('myElement', 'exampleKey');
      console.log(value); // Logs "exampleValue"
    };

    return { addData, getData };
  },
};
</script>
```

## CSS StyleManager OOP
```
tests:
  - name: "StyleManager Initialization Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/StyleManagerInitializationTests.as"
  - name: "StyleManager Registration Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/StyleManagerRegistrationTests.as"
  - name: "StyleManager Style Resolution Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/CSSStyleResolutionTests.as"
  - name: "CSS File Loading Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/CSSFileLoadingTests.as"
  - name: "CSS Parsing Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/CSSParserTests.as"
  - name: "CSS Inheritance Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/CSSInheritanceTests.as"
  - name: "Style Declaration Merging Test"
    url: "https://github.com/apache/royale-asjs/blob/master/frameworks/projects/royale/test/unit/css/StyleDeclarationMergingTests.as"
```

## CMS Pros and Cons

| CRM       | Documentation Generator | Features | Software License | API Doc URL | Most Recent Release Date | Programming Language(s) | Webhook API Doc URL |
|-----------|------------------------|----------|------------------|-------------|--------------------------|-------------------------|----------------------|
| **CiviCRM** | **Custom API-based solutions** | Typically requires integration with third-party tools or custom scripts for document automation, as native solutions are limited. | Open-source (AGPL) | [CiviCRM API Docs](https://docs.civicrm.org/dev/en/latest/api/) | April 2025 | PHP | [CiviCRM Webhooks](https://docs.civicrm.org/dev/en/latest/hooks/) |
| **Odoo** | **Odoo Studio & API-based solutions** | Provides built-in document generation via Odoo Studio, with additional customization possible through API integrations. | Open-source (LGPL) | [Odoo API Docs](https://www.odoo.com/documentation/16.0/developer.html) | April 2025 | Python | [Odoo Webhooks](https://www.odoo.com/documentation/16.0/developer/webhooks.html) |
| **Umbraco** | **Pipeline CRM** | An open-source CRM module within Umbraco's back-office, tracking opportunities, tasks, and customer interactions. | Open-source (MIT) | [Umbraco API Docs](https://docs.umbraco.com/) | April 2025 | C# (.NET) | [Umbraco Webhooks](https://docs.umbraco.com/umbraco-cms/integrations/webhooks) |
| **Liferay CMS** | **Liferay DXP CMS** | Provides content management, document storage, and workflow automation, with AI-powered content creation and analytics. | Proprietary (Enterprise) | [Liferay API Docs](https://learn.liferay.com/w/dxp/apis/) | April 2025 | Java | [Liferay Webhooks](https://learn.liferay.com/w/dxp/apis/webhooks.html) |

## From Wordpress
## Static Site
* https://blog.okturtles.org/2024/10/convert-wordpress-to-static-site/
* https://kb.hosting.com/docs/converting-your-wordpress-site-to-a-static-site

## Node.js
```
articles:
  - title: "Why we migrated from WordPress to NodeJS"
    url: "https://polyfable.com/articles/wordpress-to-nodejs/"
    summary: >
      This blog post details the decision to migrate from WordPress to Node.js, emphasizing performance improvements,
      scalability concerns, and the difficulties of maintaining a plugin-heavy WordPress site. The authors describe their
      transition to a more modern JavaScript-based stack that allows for greater flexibility and speed in their web application.

  - title: "Moving from WordPress to Node.js for scalability"
    url: "https://dev.to/someauthor/migrating-from-wordpress-to-nodejs-for-performance-3abc"
    summary: >
      The article explores the technical reasons behind switching from WordPress to Node.js, particularly focusing on
      how Node.js provided better concurrency, API management, and optimized handling of large-scale traffic. The author
      shares insights into rewriting a WordPress application into a JavaScript-based solution for improved efficiency.
```

## Dynamic Vue3 Component in Nuxt2
| **Step**                        | **Details**                                                                 |
|--------------------------------|---------------------------------------------------------------------------|
| **1. Install Vue 3**           | Run `npm install vue@next` to install Vue 3 separately without interfering with Nuxt 2. |
| **2. Create Vue 3 Component**  | Define a standalone Vue 3 component using `createApp()` and `h()`. Example: |
|                                | ```js |
|                                | import { createApp, h } from 'vue'; |
|                                | const MyVue3Component = { render() { return h('div', 'Vue 3 inside Nuxt 2!'); }}; |
|                                | export default MyVue3Component; |
|                                | ``` |
| **3. Mount Vue 3 in Nuxt 2**   | Use `onMounted()` to dynamically mount the Vue 3 component inside a Vue 2 page. Example: |
|                                | ```vue |
|                                | <template><div ref="vue3Container"></div></template> |
|                                | <script> |
|                                | import { onMounted, ref } from '@vue/composition-api'; |
|                                | import { createApp } from 'vue'; import MyVue3Component from '~/components/myVue3Component.js'; |
|                                | export default { setup() { const vue3Container = ref(null); |
|                                | onMounted(() => createApp(MyVue3Component).mount(vue3Container.value)); return { vue3Container }; }}; |
|                                | </script> |
|                                | ``` |
| **4. Install Composition API** | Since Vue 3 relies on Composition API, install `@vue/composition-api`: `npm install @vue/composition-api` |
| **5. Register Composition API** | Add `Vue.use(VueCompositionAPI);` in `plugins/composition-api.js` to enable Vue 3 features in Nuxt 2. |
| **Key Considerations**         | - Vue 3 components **don’t work natively** in Nuxt 2. |
|                                | - **Dynamic mounting** is required to inject Vue 3 into Vue 2 pages. |
|                                | - Vue 3 features like **Composition API** require compatibility layers. |

| **Resources**                  | **Links**                                                                  |
|--------------------------------|---------------------------------------------------------------------------|
| Nuxt Vue.js Development Guide  | [Nuxt Docs](https://nuxt.com/docs/guide/concepts/vuejs-development)       |
| Using Vue 3 with Nuxt          | [Guide](https://michaelawad.io/using-nuxt-with-vuejs-class-based-typescript-components/) |

### Nuxt 2 to Nuxt 3 Migration Plan
* https://dev.to/nikhilverma/from-vue-2-to-3-a-long-journey-58ff
* https://www.johnpapa.net/vue2-to-vue3/
* https://koenwoortman.com/vuejs-template-should-contain-exactly-one-root-element/
* https://madewithvuejs.com/vue-frag
* https://expertbeacon.com/from-vue-2-to-vue-3-a-detailed-migration-walkthrough/
* https://vuejs.org/guide/extras/composition-api-faq
* https://handbook.gitlab.com/handbook/company/working-groups/vuejs-3-migration/
* https://www.yeschat.ai/gpts-9t55QZk9egn-Vue-3-Migrator
* https://dev.to/mescius/migrating-from-vue-2-to-vue-3-1-1ng1
* https://stackoverflow.com/questions/63663608/can-vue2-components-be-used-in-vue3

### Framework Maturity Models
```
maturity_models:
  - organization: "NIST"
    maturity_model: "Cybersecurity Framework Maturity Model"
    topic: "Security"
    url: "https://www.nist.gov/cyberframework"
    summary: "Provides a cybersecurity framework to help organizations assess and mature their security controls and risk management practices."

  - organization: "TMMi Foundation"
    maturity_model: "Test Maturity Model integration (TMMi)"
    topic: "Testability"
    url: "https://www.tmmi.org/"
    summary: "Offers a structured model to evaluate and improve the maturity of software testing processes within organizations."

  - organization: "CMMI Institute"
    maturity_model: "Capability Maturity Model Integration (CMMI)"
    topic: "Compliance, Testability, Process Improvement"
    url: "https://cmmiinstitute.com/"
    summary: "Provides comprehensive models for process improvement that address areas such as compliance, quality assurance, and test maturity within software and process development."

  - organization: "DAMA International"
    maturity_model: "Data Management Maturity (DMM) Model"
    topic: "Data Governance"
    url: "https://www.dama.org/"
    summary: "Delivers guidelines and maturity models to help organizations assess and advance their data governance practices, ensuring data quality and effective management."

  - organization: "EDM Council"
    maturity_model: "Data Management Capability Assessment Model (DCAM)"
    topic: "Data Governance, Compliance"
    url: "https://edmcouncil.org/"
    summary: "Focuses on best practices for data management by providing a capability model that assists organizations in evaluating and enhancing their data governance and compliance frameworks."

  - organization: "The Open Group"
    maturity_model: "TOGAF Maturity Model"
    topic: "Interoperability, Portability"
    url: "https://www.opengroup.org/"
    summary: "Through frameworks like TOGAF, The Open Group offers maturity models that guide organizations in improving enterprise architecture, with a focus on achieving better interoperability and portability among systems."

  - organization: "W3C"
  - maturity_model: "Accessibility Maturity Model"
  - topic: "Accessibility"
  - url: "https://www.w3.org/TR/maturity-model/"
  - summary: "Digital accessibility is a human right"
```
 
### Nuxt Bridge: Installing Composition API

```
installation:
  remove_legacy:
    command: "npm uninstall @vue/composition-api @nuxtjs/composition-api"
    description: "Removes outdated Composition API dependencies that were used in Nuxt 2."

  enable_composition_api:
    file: "nuxt.config.js"
    settings:
      bridge:
        capi: true  # Enables Composition API in Nuxt Bridge
        nitro: false # Set to true if transitioning to Nuxt 3's Nitro engine
    description: "Activates Composition API inside Nuxt Bridge configuration."

  remove_manual_plugin:
    file: "plugins/composition-api.js"
    remove_code: |
      import Vue from 'vue';
      import VueCompositionAPI from '@vue/composition-api';
      Vue.use(VueCompositionAPI);
    description: "Nuxt Bridge automatically imports Composition API, so manual plugin registration is unnecessary."

  update_imports:
    before: |
      import { ref, computed, useRoute } from '@nuxtjs/composition-api';
    after: |
      import { ref, computed } from 'vue';
      import { useRoute } from '#imports';
    description: "Replaces outdated imports with Nuxt Bridge-compatible ones."

  removed_composables:
    list:
      - name: "withContext"
        alternative: "No replacement"
      - name: "useStatic"
        alternative: "No replacement (consider fetching data dynamically)"
      - name: "reqRef / reqSsrRef"
        alternative: "Use 'ssrRef' instead"
    description: "Some Composition API functions from Nuxt 2 are unavailable in Nuxt Bridge."
```

## Browser Specific HTML
* https://www.w3.org/TR/voice-intro/

## Framework Specific HTML
* https://www.youtube.com/watch?v=x-lta8OwriE

## CSSOM and HandleEvent
### HandleEvent
#### Data Binder
```
class DataBinder {
  constructor(model) {
    this.model = model;
  }

  handleEvent(event) {
    const el = event.target;
    const key = el.getAttribute('data-bind');
    if (!key) return;

    if (event.type === 'input') {
      this.model[key] = el.value;
    } else if (event.type === 'change') {
      this.model[key] = el.value;
    }

    // Optional: reflect model back to DOM
    document.querySelectorAll(`[data-bind="${key}"]`).forEach(node => {
      if (node !== el) node.value = this.model[key];
    });
  }
}
```
```
<input data-bind="username" type="text" />
<input data-bind="username" type="textarea" />
<script>
const model = { username: '' };
const binder = new DataBinder(model);

document.querySelectorAll('[data-bind]').forEach(el => {
  el.addEventListener('input', binder);
  el.addEventListener('change', binder);
});
</script>
```

#### Click Events
```
handleEvent_examples:
  description: >
    Usage of the handleEvent method for click events across React, Vue, and jQuery.
    Demonstrates how to use an EventListener with an object that defines a handleEvent method.

  react:
    setup: useEffect with useRef
    code: |
      import { useEffect, useRef } from 'react';

      class ClickHandler {
        handleEvent(event) {
          console.log('React: clicked', event.target);
        }
      }

      function App() {
        const btnRef = useRef();

        useEffect(() => {
          const handler = new ClickHandler();
          const btn = btnRef.current;
          btn.addEventListener('click', handler);
          return () => btn.removeEventListener('click', handler);
        }, []);

        return <button ref={btnRef}>Click Me</button>;
      }

  vue:
    setup: mounted lifecycle with $refs
    code: |
      <template>
        <button ref="btn">Click Me</button>
      </template>

      <script>
      class ClickHandler {
        handleEvent(event) {
          console.log('Vue: clicked', event.target);
        }
      }

      export default {
        mounted() {
          const handler = new ClickHandler();
          this.$refs.btn.addEventListener('click', handler);
        },
        beforeUnmount() {
          this.$refs.btn.removeEventListener('click', handler);
        }
      }
      </script>

  jquery:
    setup: Vanilla JS inside jQuery context
    code: |
      <button id="btn">Click Me</button>

      <script>
        class ClickHandler {
          handleEvent(event) {
            console.log('jQuery: clicked', event.target);
          }
        }

        const handler = new ClickHandler();
        document.getElementById('btn').addEventListener('click', handler);
      </script>
```
#### CSSOM
```
css_custom_properties_frameworks:
  description: >
    Demonstrates how CSS custom properties can be used in React, Vue, and jQuery
    to avoid repaints and reflows by shifting visual state management into the CSSOM.
    This technique leverages paint-only updates for performance optimization.

  rationale:
    benefits:
      - Avoids layout recalculations (reflows) by not modifying DOM structure or layout-affecting styles.
      - Enables smooth transitions and theme changes using GPU-accelerated properties.
      - Keeps logic and styling decoupled, improving maintainability and scalability.

    best_practices:
      - Use properties like `background`, `opacity`, and `transform` to avoid reflows.
      - Avoid changing `width`, `height`, `margin`, or `position` dynamically.
      - Prefer `visibility: hidden` over `display: none` when hiding elements without layout impact.
      - Use `requestAnimationFrame()` for batching visual updates.

  react:
    setup: useRef and useEffect to update CSS custom property
    code: |
      import { useEffect, useRef } from 'react';

      function App() {
        const boxRef = useRef();

        useEffect(() => {
          boxRef.current.style.setProperty('--box-color', 'coral');
        }, []);

        return (
          <div
            ref={boxRef}
            style={{
              width: '100px',
              height: '100px',
              background: 'var(--box-color)',
              transition: 'background 0.3s ease'
            }}
          />
        );
      }

  vue:
    setup: mounted lifecycle hook with $refs
    code: |
      <template>
        <div class="box" ref="box">CSSOM Powered</div>
      </template>

      <script>
      export default {
        mounted() {
          this.$refs.box.style.setProperty('--box-color', 'lightgreen');
        }
      }
      </script>

      <style>
      .box {
        width: 100px;
        height: 100px;
        background: var(--box-color);
        transition: background 0.3s ease;
      }
      </style>

  jquery:
    setup: DOM ready handler with native CSSOM access
    code: |
      <div class="box">CSSOM Powered</div>

      <script>
        $(document).ready(function () {
          $('.box')[0].style.setProperty('--box-color', 'lightblue');
        });
      </script>

      <style>
      .box {
        width: 100px;
        height: 100px;
        background: var(--box-color);
        transition: background 0.3s ease;
      }
      </style>
```
#### Theming
```
theme_switching_css_custom_properties:
  description: >
    Demonstrates how to switch between a light theme (black text on white background)
    and a dark theme (white text on black background) using CSS custom properties
    in React, Vue, and jQuery. This approach avoids layout reflows by updating
    paint-only properties via the CSSOM.

  rationale:
    technique: CSS custom property binding
    benefits:
      - Efficient theme switching without DOM re-rendering
      - Centralized styling via variables
      - Smooth transitions using GPU-accelerated properties
    variables:
      - --bg-color
      - --text-color

  react:
    setup: useRef and useEffect to toggle theme
    code: |
      import { useRef, useState } from 'react';

      function App() {
        const boxRef = useRef();
        const [darkMode, setDarkMode] = useState(false);

        const toggleTheme = () => {
          const root = boxRef.current;
          if (darkMode) {
            root.style.setProperty('--bg-color', '#ffffff');
            root.style.setProperty('--text-color', '#000000');
          } else {
            root.style.setProperty('--bg-color', '#000000');
            root.style.setProperty('--text-color', '#ffffff');
          }
          setDarkMode(!darkMode);
        };

        return (
          <div
            ref={boxRef}
            style={{
              background: 'var(--bg-color)',
              color: 'var(--text-color)',
              transition: 'all 0.3s ease',
              padding: '1rem'
            }}
          >
            <button onClick={toggleTheme}>Toggle Theme</button>
            <p>Hello from React</p>
          </div>
        );
      }

  vue:
    setup: mounted hook with $refs and reactive toggle
    code: |
      <template>
        <div ref="box" class="box">
          <button @click="toggleTheme">Toggle Theme</button>
          <p>Hello from Vue</p>
        </div>
      </template>

      <script>
      export default {
        data() {
          return { darkMode: false };
        },
        mounted() {
          this.setTheme();
        },
        methods: {
          toggleTheme() {
            this.darkMode = !this.darkMode;
            this.setTheme();
          },
          setTheme() {
            const box = this.$refs.box;
            box.style.setProperty('--bg-color', this.darkMode ? '#000000' : '#ffffff');
            box.style.setProperty('--text-color', this.darkMode ? '#ffffff' : '#000000');
          }
        }
      }
      </script>

      <style>
      .box {
        background: var(--bg-color);
        color: var(--text-color);
        transition: all 0.3s ease;
        padding: 1rem;
      }
      </style>

  jquery:
    setup: DOM ready with CSSOM manipulation
    code: |
      <div class="box">
        <button id="toggleBtn">Toggle Theme</button>
        <p>Hello from jQuery</p>
      </div>

      <script>
        $(document).ready(function () {
          let darkMode = false;
          $('#toggleBtn').on('click', function () {
            const box = $('.box')[0];
            if (darkMode) {
              box.style.setProperty('--bg-color', '#ffffff');
              box.style.setProperty('--text-color', '#000000');
            } else {
              box.style.setProperty('--bg-color', '#000000');
              box.style.setProperty('--text-color', '#ffffff');
            }
            darkMode = !darkMode;
          });
        });
      </script>

      <style>
      .box {
        background: var(--bg-color);
        color: var(--text-color);
        transition: all 0.3s ease;
        padding: 1rem;
      }
      </style>
```

## Frameworkless TDD

### Generic TDD Checklist (Framework‑Agnostic, No Mocking Required)

A universal checklist for building testable software when mocking external systems is impossible and inline assertions are the only verification mechanism.

---

#### 1. Extract all logic into pure functions

- [ ] No side effects  
- [ ] No network or filesystem access  
- [ ] No global state  
- [ ] Deterministic output for identical input  
- [ ] Inline assertions validate assumptions  
- [ ] All business rules live here  

**Benefits**
- Pure functions remain fully testable without mocks.
- No dependency on any testing framework features.
- Deterministic behavior ensures stable, fast tests.

**PR Review Notes**
- **For:** Logic is isolated and easy to reason about.  
- **Against:** Requires discipline to maintain purity boundaries.

---

#### 2. Write tests that target only pure functions

- [ ] Tests cover all branches of pure logic  
- [ ] Tests assert shape, type, and invariants  
- [ ] Tests run without environment configuration  
- [ ] Tests run without credentials or external services  
- [ ] Tests do not import or reference external‑system clients  

**Benefits**
- Tests are lightweight and portable.
- No reliance on mocking libraries or patching.
- Tests never break due to environment drift.

**PR Review Notes**
- **For:** Tests are deterministic and easy to review.  
- **Against:** Reviewers must ensure no hidden dependencies creep in.

---

#### 3. Build a “fake client” using only pure functions

- [ ] Implements the same interface as the real client  
- [ ] Uses pure functions for all validation  
- [ ] Contains inline assertions for contract enforcement  
- [ ] Returns deterministic canned values  
- [ ] Enables testing of higher‑level logic without external systems  

**Benefits**
- Fully testable stand‑in without mocks.
- Higher‑level logic remains isolated from infrastructure.
- Inline assertions enforce correctness without external tooling.

**PR Review Notes**
- **For:** Interface contracts become explicit and reviewable.  
- **Against:** Fake client must be kept in sync with the real client.

---

#### 4. Write business logic against an interface, not the real client

- [ ] Business logic depends only on the interface  
- [ ] Business logic is tested using the fake client  
- [ ] No business logic imports the real client module  
- [ ] All branching and decision‑making stays testable  

**Benefits**
- Business logic stays decoupled and testable.
- No framework‑specific dependency injection required.
- Easier to reason about and maintain.

**PR Review Notes**
- **For:** Clear separation of concerns.  
- **Against:** Requires reviewers to enforce interface purity.

---

#### 5. Implement the real external‑system client last

- [ ] Contains zero business logic  
- [ ] Delegates all transformations to pure functions  
- [ ] Performs only transport‑level operations  
- [ ] Uses inline assertions to validate request/response shape  
- [ ] Avoids branching, loops, or complex logic  

**Benefits**
- The real client becomes a thin, verifiable shell.
- No untested logic hides inside the external boundary.
- Inline assertions catch shape mismatches without mocks.

**PR Review Notes**
- **For:** Easy to audit; minimal surface area for bugs.  
- **Against:** Reviewers must ensure no logic creeps into the client.

---

#### 6. Use inline assertions as your only verification mechanism

- [ ] Assertions validate input shape  
- [ ] Assertions validate output shape  
- [ ] Assertions enforce invariants  
- [ ] Assertions guard against malformed external responses  
- [ ] Assertions replace mocks as your safety net  

**Benefits**
- Immediate, framework‑free correctness guarantees.
- No need for specialized assertion libraries.
- Invariants enforced in production and tests.

**PR Review Notes**
- **For:** Assumptions become explicit and reviewable.  
- **Against:** Some environments disable assertions by default.

---

#### 7. Run the real client manually for smoke tests

- [ ] Manual execution verifies connectivity  
- [ ] Assertions catch shape mismatches  
- [ ] No automated tests depend on external systems  
- [ ] No reliance on network availability or credentials  

**Benefits**
- Avoids brittle integration tests.
- Maintains confidence in the external boundary.
- System remains portable and environment‑independent.

**PR Review Notes**
- **For:** Clear separation between smoke tests and unit tests.  
- **Against:** Manual steps may be overlooked.

---

#### Dependabot Considerations

##### Why this approach is easier than one with Dependabot‑managed dependencies

**Advantages**
- Pure‑function‑centric design minimizes external dependencies, reducing Dependabot noise.  
- No mocking libraries, test frameworks, or DI frameworks means fewer version bumps.  
- Fewer transitive dependencies means fewer security alerts and fewer PRs to review.  
- Inline assertions eliminate the need for assertion libraries that Dependabot would track.  
- Fake client avoids the need for test‑only libraries that Dependabot would update.  
- Real client is thin, so dependency updates rarely break logic.

**PR Review Notes**
- **For:**  
  - Reviewers spend less time triaging Dependabot PRs.  
  - Dependency updates are less risky because logic is isolated.  
  - Reduced cognitive load: fewer libraries, fewer breaking changes.  
- **Against:**  
  - Some reviewers may prefer richer tooling that introduces more dependencies.  
  - Teams accustomed to framework‑heavy testing may resist the minimal‑dependency model.

---

#### Why This Approach Beats Framework‑Heavy Testing

- No dependency on a specific testing framework.  
- No reliance on mocking libraries.  
- No brittle integration tests.  
- No hidden logic in external‑system clients.  
- Faster, deterministic tests.  
- Easier to port across languages and environments.  
- Fewer dependencies for Dependabot to manage.  
- PR reviews become simpler because logic is isolated and explicit.


## Cost/Benefit Analysis

### YUI3 vs COBOL: Cost/Benefit and Security FAQ

#### Why are YUI3 and COBOL even comparable?

Both are legacy technologies that continue to run in production long after their ecosystems ended.  
Both persist because replacing them is more expensive or risky than leaving them in place.

#### What is the cost/benefit profile of keeping YUI3?

##### Benefits
- No engineering cost if the code is left untouched.
- Legacy UI surfaces continue to function due to browser backward compatibility.
- Rewrites are expensive and often not tied to revenue.
- Static assets do not degrade unless the environment changes.

##### Costs
- No updates, patches, or new features.
- Hard to hire engineers familiar with YUI3.
- Technical debt accumulates until a redesign becomes unavoidable.

##### Summary
Keeping YUI3 is cheap in the short term and costly in the long term, but many companies accept this because the UI is non‑critical.

### What is the cost/benefit profile of keeping COBOL?

#### Benefits
- Extremely stable and proven over decades.
- Embedded in mission‑critical financial and governmental systems.
- Rewrites are dangerous because business logic is deeply intertwined with the code.
- COBOL engineers still exist, and training new ones is possible.

#### Costs
- Modernization is expensive and risky.
- Integration with modern systems requires wrappers or middleware.
- Talent pipeline is shrinking.

#### Summary
Keeping COBOL is expensive but safer than rewriting systems that handle money, identity, or compliance.


### Why is YUI3 considered “cheap to ignore”?

Because it runs in the browser, and the browser does the heavy lifting.  
As long as the static YUI3 bundle loads, the UI works.  
No server‑side logic depends on it, and no financial correctness is at stake.

### Why is COBOL considered “cheap to trust”?

Because it runs on mainframes designed for reliability, isolation, and controlled access.  
The cost of rewriting a COBOL system is higher than the cost of maintaining the environment around it.

### How are YUI3’s security risks mitigated?

YUI3 is protected by the browser environment, not by the library itself.

Mitigations include:
- Browser sandboxing
- Same‑origin policy
- Content Security Policy (CSP)
- Automatic browser security patches
- Reverse proxies and modern authentication layers
- Immutable static asset hosting

YUI3 survives because the browser shields it from most modern attack vectors.

### How are COBOL’s security risks mitigated?

COBOL is protected by the mainframe environment, not by the language.

Mitigations include:
- Physical security of mainframes
- Network segmentation
- Strict access control systems (RACF, ACF2, Top Secret)
- Transaction monitors (CICS, IMS)
- OS‑level patches and hardware isolation
- Limited exposure to the public internet

COBOL survives because the mainframe is a fortress.

### Which one is riskier to leave in place?

They are risky in different ways.

- YUI3 risk: UI breakage, lack of maintainability, outdated patterns.  
- COBOL risk: institutional dependency, talent scarcity, modernization difficulty.

Neither is inherently insecure; both rely on hardened environments.


### Why don’t companies just rewrite them?

#### YUI3
Rewriting UI surfaces costs money and rarely increases revenue.

#### COBOL
Rewriting core financial systems risks catastrophic failure.

In both cases, the cost of change outweighs the cost of stasis.

### Who are the largest public users of YUI3, and how do they use it?

#### Largest Public Users
- Yahoo (various legacy surfaces)
- Flickr (legacy UI components)
- Some inherited corporate intranet tools built during 2010–2014

#### Scope of Use
YUI3 is used only in:
- legacy UI pages that have not been rewritten
- static asset bundles that have not been removed
- older internal dashboards that are low priority

It is not used for:
- new product development
- modern interactive surfaces
- mobile-first experiences

#### Roadmap Going Forward
There is no roadmap for YUI3 itself.  
The roadmap is:
- freeze the code
- gradually replace pages that still depend on it
- wrap legacy surfaces behind modern authentication and proxies
- migrate to React, Preact, Vue, or internal frameworks

YUI3 is in permanent sunset mode.  
It survives only because rewriting is expensive and low priority.

### Who are the largest public users of COBOL, and how do they use it?

#### Largest Public Users
- Major U.S. banks (JPMorgan Chase, Bank of America, Wells Fargo)
- Global financial institutions (HSBC, Deutsche Bank)
- Government agencies (IRS, Social Security Administration, state unemployment systems)
- Insurance companies (MetLife, AIG)
- Large mainframe‑dependent enterprises (airlines, logistics firms)

#### Scope of Use
COBOL is used for:
- core transaction processing
- account ledgers
- batch jobs
- compliance and reporting systems
- identity and entitlement logic
- payment routing and settlement

It is not used for:
- front‑end interfaces
- mobile apps
- modern web services (except via wrappers)

#### Roadmap Going Forward
The roadmap is not “replace COBOL.”  
The roadmap is:
- maintain mainframes
- modernize around COBOL using APIs and middleware
- gradually refactor small modules only when safe
- train new COBOL engineers as needed
- avoid full rewrites due to catastrophic risk

COBOL is in long‑term preservation mode.  
It survives because rewriting it is more dangerous than maintaining it.

### Why do both YUI3 and COBOL remain in production despite being obsolete?

Because the cost/benefit math is different for each:

- YUI3: cheap to ignore  
- COBOL: expensive to replace  

Both remain secure because:
- YUI3 is sandboxed by the browser
- COBOL is isolated by the mainframe

Neither is secure because of the technology itself.  
Both are secure because of the environment around them.

### What is the combined takeaway?

YUI3 persists because companies avoid spending money on rewriting non‑critical UI.  
COBOL persists because companies avoid risking the failure of mission‑critical financial systems.

Both remain in use because the safest, cheapest option is to leave them where they are.

## Flask MVC
```
backend/
├── app.py
│
├── models/                         # M = Models
│   ├── user.py
│   └── ...
│
├── repositories/                   # DB access
│   ├── user_repo.py
│   └── ...
│
├── domain/                         # Event constants (sibling of services + subscriptions)
│   ├── user_events.py
│   └── record_events.py
│
├── services/                       # Anything with Blueprints or calling publishers
│   │
│   ├── api/                        # Controllers (Blueprints)
│   │   ├── user_bp.py              # calls publishers
│   │   └── ...
│   │
│   ├── views/                      # V = Views (JSON serializers)
│   │   ├── user_view.py            # exports view functions
│   │   └── ...
│   │
│   └── __init__.py
│
├── subscriptions/                  # Sibling of services
│   ├── publishers.py               # publish_user_fetch(), etc.
│   └── __init__.py                 # ALL subscribers registered here
│
└── pyproject.toml
```

### Data Pipeline

* Blueprint → publishers.publish(USER_FETCH)
  *  subscriptions/__init__.py subscriber calls service logic
  *  service calls repo
  *  subscriber calls view
  *  controller returns JSON

## Vue + Flask
```
project-root/
├── backend/
│   ├── app.py
│   │
│   ├── models/                         # M = Models
│   │   ├── user.py
│   │   ├── record.py
│   │   └── ...
│   │
│   ├── repositories/                   # DB access layer
│   │   ├── user_repo.py
│   │   ├── record_repo.py
│   │   └── ...
│   │
│   ├── domain/                         # Event constants (sibling of services + subscriptions)
│   │   ├── user_events.py
│   │   ├── record_events.py
│   │   └── ...
│   │
│   ├── services/                       # Anything with Blueprints or calling publishers
│   │   ├── api/                        # C = Controllers (Blueprints)
│   │   │   ├── user_bp.py              # calls publishers
│   │   │   ├── record_bp.py
│   │   │   └── ...
│   │   │
│   │   ├── views/                      # V = Views (JSON serializers)
│   │   │   ├── user_view.py
│   │   │   ├── record_view.py
│   │   │   └── ...
│   │   │
│   │   └── __init__.py
│   │
│   ├── subscriptions/                  # Sibling of services
│   │   ├── publishers.py               # publish_user_fetch(), publish_record_fetch(), etc.
│   │   └── __init__.py                 # ALL subscribers registered here
│   │
│   └── requirements.txt
│
└── frontend/
    ├── src/
    │   ├── store/                     # M = Model (Vuex)
    │   │   ├── index.js
    │   │   ├── modules/
    │   │   │   ├── users.js
    │   │   │   ├── records.js
    │   │   │   └── ...
    │   │
    │   ├── views/                     # V = Views (UI or headless)
    │   │   ├── UsersView.vue
    │   │   ├── RecordsView.vue
    │   │   └── ...
    │   │
    │   ├── router/                    # C = Controller (Vue Router)
    │   │   ├── index.js               # publishes events via body mutation
    │   │   └── routes.js
    │   │
    │   ├── pubsub/                    # MutationObserver bus
    │   │   ├── observer.js            # MutationObserver setup
    │   │   ├── events.js              # event constants
    │   │   └── subscribers.js         # store + view subscribers
    │   │
    │   └── main.js
    │
    └── package.json
```

## Framework Metaphors
### Flask
- route -> function -> return
- request -> context -> response
- template -> variable -> render
- SQLAlchemy -> model -> session -> commit

### Spring Boot
- @RestController -> @Service -> @Repository
- starter -> autoconfiguration -> capability
- entity -> JPA repository -> CRUD

### EDIFACT
- segment -> element -> component
- UNH/UNB -> envelope
- qualifier -> meaning -> mapping rule

### Lightning Web Components
- HTML template -> reactive binding
- JS controller -> tracked state
- Meta XML -> visibility
- wire adapter -> Apex -> data

### RStudio
- tidyverse -> verbs -> dataframe semantics
- Shiny -> reactive graph
- RMarkdown -> chunk -> render

### Storybook
- component -> props -> controls
- story -> args -> template function
- decorator -> wrapper

### Drupal
- entity -> field -> storage -> view mode
- module -> hook -> alter -> service
- route -> controller -> render array

### MIT Scratch
- event block -> stack -> execution flow
- sprite -> costume -> stage
- motion -> looks -> control -> sensing
- broadcast -> message -> handler

### Roblox Studio
- Instance -> Parent -> Children
- event -> Connect -> function
- property -> change -> replication
- Service -> API -> method call

### Android Studio
- Activity -> View -> XML layout
- Manifest -> permissions -> components
- Gradle -> dependency -> build variant
- Jetpack -> lifecycle -> ViewModel -> LiveData

### Oxygen XML Studio
- XML -> XSD -> validation
- XSLT -> template -> match -> apply-templates
- XPath -> node selection -> predicate
- DITA -> topic -> map -> specialization

### Liferay Studio
- module -> service -> component
- portlet -> MVC -> render/action/resource
- fragment -> override -> theme
- service builder -> entity -> persistence

## JavaScript and REST API Abstraction

### 1. What is this architecture trying to achieve?

The architecture creates a database-agnostic application platform where:

- script-db describes resources, actions, and flows.
- AtomPub provides a uniform resource abstraction.
- PostgREST exposes PostgreSQL as an HTTP resource server.
- UIML defines the frontend declaratively.


### 2. How does AtomPub map onto PostgreSQL through PostgREST?

AtomPub concepts map directly:

- Collections map to tables or views.
- Entries map to rows.
- Categories map to enums or join tables.
- The service document maps to a PostgreSQL function exposed as an RPC endpoint.
- CRUD maps to HTTP verbs that PostgREST translates into SQL operations.

### 3. How does UIML fit into this architecture?

UIML becomes the frontend abstraction layer that binds UI components to AtomPub resources and script-db actions.

UIML provides:

- Declarative component trees.
- Bindings to resource fields.
- Event-to-action mappings.
- Device-independent UI semantics.
- Separation of structure, style, and behavior.

### 4. What does script-db contribute?

script-db is the glue language that binds:

- UIML views.
- AtomPub resources.
- Declarative actions.
- Navigation flows.

It is intentionally non-imperative.

### 5. What are the pros and cons of AtomPub as the database abstraction?

#### Pros:

- Uniform resource model across SQL, NoSQL, and file-based systems.
- Hypermedia-friendly navigation.
- Schema-agnostic content representation.
- Transport-agnostic CRUD semantics.
- Composable collections and categories.

#### Cons:

- XML verbosity.
- No native join semantics.
- Less modern tooling compared to JSON-first APIs.
- PUT semantics differ from PATCH-oriented systems.

### 6. What are the pros and cons of PostgREST as the AtomPub transport?

#### Pros:

- Zero application server.
- Automatic CRUD for tables and views.
- Row-Level Security support.
- OpenAPI generation.
- High performance.

#### Cons:

- PATCH instead of PUT.
- No native XML output.
- URI design tied to table/view names.
- Business logic must be written in SQL.

### 7. What are the pros and cons of PostgreSQL as the AtomPub backend?

#### Pros:

- Strong typing.
- Native XML support.
- Views as curated collections.
- Row-Level Security.
- Triggers for invariants.

#### Cons:

- No hierarchical storage.
- No built-in Atom categories.
- XML slower than JSONB.

### 8. What are the pros and cons of UIML as the frontend abstraction?

#### Pros:

- Device-independent UI specification.
- Separation of structure, style, and behavior.
- Declarative bindings to data.
- Reusable component definitions.
- Consistent across platforms.

#### Cons:

- Requires a UIML renderer.
- Not widely adopted today.
- Limited expressive power for custom widgets.

### 9. What are the pros and cons of script-db as the top-level language?

Pros:

- Database-agnostic.
- Declarative UI, actions, and flows.
- Resource-centric.
- Composable.
- Predictable execution model.

Cons:

- Requires AtomPub discipline.
- No imperative logic.
- Adapters needed for non-AtomPub backends.
- Learning curve for declarative thinking.

### 10. What does the full stack look like (in words)?

- script-db describes the application.
- UIML describes the UI.
- AtomPub defines the resource model.
- PostgREST exposes PostgreSQL as resources.
- PostgreSQL stores the data and generates Atom XML.

### 11. What is the biggest advantage of this architecture?

It creates a fully declarative application platform with no application server, no ORM, and no imperative glue.

#### 12. What is the biggest drawback?

You must think in resources, not objects or endpoints. This is a conceptual shift.


### 13. What about porting PostgREST to SQLite?

Porting PostgREST to SQLite would allow script-db and AtomPub applications to run on lightweight, embedded, or offline-first environments.

#### User Story:  
As a systems architect, I want a SQLite-compatible version of PostgREST so that I can deploy AtomPub-based applications in edge devices, offline environments, and single-file portable deployments without requiring a full PostgreSQL server.

#### Acceptance Criteria:

- The SQLite-based server must expose AtomPub-style collections that behave identically to their PostgreSQL counterparts.
- The server must support CRUD operations through HTTP verbs without requiring an application server.
- The server must support views or equivalent mechanisms for curated collections.
- The server must provide a service document that lists available collections.
- The server must support row-level access control or a functional equivalent appropriate for SQLite.
- The server must run without external dependencies beyond SQLite itself.

#### Definition of Done:

- A working prototype exists that exposes SQLite tables as AtomPub collections.
- The prototype supports GET, POST, PATCH/PUT, and DELETE operations.
- The prototype passes a compatibility test suite that mirrors PostgREST behavior for basic CRUD.
- The service document is generated dynamically from SQLite metadata.
- The implementation can run as a single binary or script with no external services.
- Documentation exists describing how to configure, deploy, and use the SQLite-based server.

### 14. How can the GitHub API update story status automatically?

GitHub exposes events and metadata that can be used to update story status in an external system or in GitHub Issues themselves.

The following events can be used to drive automation:

- Commits to a feature branch indicate that a story is “In Progress.”
- A merge into a QA branch indicates that a story is “Ready for QA.”
- A merge into a main branch indicates that a story is “Done” or “Released.”
- Code review comments indicate that a story is “Needs Review” or “Changes Requested.”
- Test coverage reports indicate that a story is “Blocked,” “At Risk,” or “Ready for Merge” depending on thresholds.

#### User Story:  
As a delivery engineer, I want story status to update automatically based on GitHub activity so that the project board always reflects the true state of development without requiring manual updates.

##### Acceptance Criteria:

- When a commit is pushed to a feature branch, the associated story moves to “In Progress.”
- When a pull request is opened, the story moves to “In Review.”
- When review comments are added requesting changes, the story moves to “Changes Requested.”
- When a pull request is merged into the QA branch, the story moves to “Ready for QA.”
- When a pull request is merged into the main branch, the story moves to “Done” or “Released.”
- When test coverage drops below an agreed threshold, the story moves to “At Risk.”
- When test coverage meets or exceeds the threshold, the story moves to “Ready for Merge.”

#####  Definition of Done:

- A GitHub workflow or external automation service listens to repository events.
- Story status updates automatically without human intervention.
- The automation correctly handles commits, pull requests, merges, reviews, and coverage reports.
- The project board reflects real-time status for all active stories.
- Documentation exists describing how the automation works and how to maintain it.

```
+================================================================================================+
|                                      SME 2026                                                  |
|                               [BIG NAME + TITLE]                                               |
|                          "Senior"                                                              |
+================================================================================================+

+----------------------+------------------------------+-------------------------------------------+
| CONTACT              | PROFILE                      | CORE STACK (ICON GRID)                    |
|----------------------|------------------------------|-------------------------------------------|
| email                | Short 2–3 line summary:      | [JS]  JavaScript                          |
| phone                | - Expert                     | [SQL] SQLite                              |
| location             | - SPA performance & UX       | [MVC] Middleware                          |
| GitHub               | - Testing & CI/CD            | [SOAP] CRM                                |
| LinkedIn             |                              | [REST] curl                               |
+----------------------+------------------------------+-------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| FULL STACK SKILL BARS (GRAPHIC)                                                               |
|-----------------------------------------------------------------------------------------------|
| Legacy Vanilla JS       [##########] 10/10                                                    |
| Modern Web Components     [#########-]  9/10                                                  |
| CSS                 [########--]  8/10                                                        |
| DevOps           [##########] 10/10                                                           |
| ETLs and ELTs        [#######---]  7/10                                                       |
+-----------------------------------------------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| FEATURED PROJECTS (VISUAL CARDS)                                                              |
|-----------------------------------------------------------------------------------------------|
| [CARD 1] E-commerce SPA Refactor (JS)                                                  |
|   - Cut load time by 50% (lazy loading, bundling, caching)                                    |
|   - Improved conversion +18% via UX and A/B-tested flows                                      |
|   - Tech: JS, Router, Webpack, REST API                                                       |
|                                                                                               |
| [CARD 2] Real-time Dashboard (JS + CORS)                                                      |
|   - 2K updates/sec with zero UI lag (queues, middleware, promises)                            |
|   - Reduced wasted CPU, RAM, and Disk Space                                                   |
|   - Tech: JS, SQL, Scripts, YAML, JSON                                                        |
|                                                                                               |
| [CARD 3] Component Library                                                                   |
|   - 40+ reusable components (forms, tables, charts)                                          |
|   - Cut new project setup time by 40%                                                        |
|   - Tech: Templates, Markdown, CSVs for BDD                                                         |
+-----------------------------------------------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| TIMELINE (GRAPHIC)                                                                            |
|-----------------------------------------------------------------------------------------------|
| 2020–2026  Senior AngularJS / Front-end Engineer – Company A                                 |
|            - Led SPA architecture, performance, and testing                                  |
|            - Mentored team on AngularJS best practices                                       |
|                                                                                               |
| 2016–2020  AngularJS Developer – Company B                                                   |
|            - Built dashboards, admin panels, and customer portals                            |
+-----------------------------------------------------------------------------------------------+

+-----------------------------------------------------------------------------------------------+
| CERTS / COMMUNITY                                                                             |
|-----------------------------------------------------------------------------------------------|
| - Google Mobile Web Specialist                                                                |
| - Speaker: "Scaling AngularJS SPAs" (Meetup / Conf)                                           |
| - OSS: AngularJS directives, RxJS utilities                                                   |
+-----------------------------------------------------------------------------------------------+
```

## EOL Anti-Patterns
### CVE Exposure Risk if Refactoring Is Not Done (EOL Postgres, EOL AWS Lambda Code, EOL Vue2)

| Layer | CVE Exposure Risk (%) | Why Risk Rises When EOL Code Is Not Refactored | Typical Failure Modes |
|------|------------------------|-----------------------------------------------|------------------------|
| [Database schema refactoring](https://c2.com/cgi/wiki?DatabaseRefactoring) | 75–90% | EOL Postgres engine, unpatched extensions, stale migrations, unsafe SQL paths | Injection, privilege escalation, corrupted data, unsafe PL/pgSQL |
| [Middleware dependency graph refactoring](https://c2.com/cgi/wiki?DependencyGraph) | 60–80% | EOL Lambda runtimes, outdated SDKs, stale IAM assumptions, dependency CVEs | RCE via libraries, IAM privilege drift, unsafe serialization, SSRF |
| [GUI accessibility refactoring](https://c2.com/cgi/wiki?UserInterface) | **45–65%** | Real Vue2 CVEs, outdated Vue2 runtime, vulnerable build chain, legacy DOM APIs | **XSS via Vue2 reactivity bugs, unsafe template interpolation, CSP bypasses, prototype pollution via old dependencies** |

## No Localhost

```
name: flask-nuxt-playwright-fastapi-iris

on:
  push:
  pull_request:

jobs:
  test-stack:
    runs-on: ubuntu-latest

    steps:
      # =========================================================
      # ASSUMPTIONS ABOUT REPO STRUCTURE + SUBMODULE NOTES + IRIS
      #
      # Directory layout expected:
      #
      #   /
      #   ├── flask/
      #   │     ├── app.py            # Flask entrypoint (port 5000)
      #   │     └── requirements.txt
      #   │
      #   ├── nuxt/
      #   │     ├── package.json      # Nuxt project (port 3000)
      #   │     └── pages/
      #   │
      #   ├── tests/
      #   │     └── playwright/       # Playwright tests
      #   │
      #   ├── fastapi/                # Git submodule (port 8000)
      #   │     ├── app.py
      #   │     └── requirements.txt
      #   │
      #   └── iris/                   # IRIS CE container config
      #         └── Dockerfile        # Optional, or use official image
      #
      # ---------------------------------------------------------
      # SUBMODULE NOTES:
      #
      # The "fastapi/" directory is a Git submodule pointing to
      # another repository containing a FastAPI application.
      #
      # To add it:
      #   git submodule add https://github.com/you/fastapi-app fastapi
      #
      # To update it locally:
      #   git submodule update --init --recursive
      #
      # GitHub Actions must initialize submodules explicitly unless
      # checkout@v4 is configured with submodules: true.
      #
      # FastAPI must expose:
      #   app = FastAPI()
      # inside fastapi/app.py so uvicorn can run it.
      #
      # ---------------------------------------------------------
      # IRIS NOTES:
      #
      # InterSystems IRIS Community Edition runs as a container.
      # Default ports:
      #   IRIS Management Portal -> 52773
      #   IRIS SuperServer Port  -> 1972
      #
      # In CI we expose:
      #   http://localhost:52773
      #
      # IRIS CE image:
      #   containers.intersystems.com/intersystems/iris-community:latest
      #
      # Playwright tests may hit IRIS if you expose an HTTP endpoint
      # via a REST handler or CSP page.
      #
      # =========================================================

      - name: Checkout
        uses: actions/checkout@v4
        with:
          submodules: true

      # ---------------------------------------------------------
      # 1. Initialize Git submodules (FastAPI)
      # ---------------------------------------------------------
      - name: Update submodules
        run: |
          git submodule update --init --recursive

      # ---------------------------------------------------------
      # 2. Python + Flask (port 5000)
      # ---------------------------------------------------------
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install Flask dependencies
        run: |
          pip install -r flask/requirements.txt

      - name: Start Flask (port 5000)
        run: |
          python flask/app.py &
          sleep 5

      # ---------------------------------------------------------
      # 3. Python + FastAPI (port 8000)
      # ---------------------------------------------------------
      - name: Install FastAPI dependencies
        run: |
          pip install -r fastapi/requirements.txt

      - name: Start FastAPI (port 8000)
        run: |
          uvicorn fastapi.app:app --host 0.0.0.0 --port 8000 &
          sleep 5

      # ---------------------------------------------------------
      # 4. Node + Nuxt (port 3000)
      # ---------------------------------------------------------
      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install Nuxt dependencies
        run: |
          cd nuxt
          npm ci

      - name: Build Nuxt
        run: |
          cd nuxt
          npm run build

      - name: Start Nuxt (port 3000)
        run: |
          cd nuxt
          npm run start &
          sleep 10

      # ---------------------------------------------------------
      # 5. InterSystems IRIS Community Edition (port 52773)
      # ---------------------------------------------------------
      - name: Start IRIS Community Edition (port 52773)
        run: |
          docker run -d \
            -p 52773:52773 \
            -p 1972:1972 \
            --name iris \
            containers.intersystems.com/intersystems/iris-community:latest
          sleep 20
        # IRIS Management Portal:
        #   http://localhost:52773/csp/sys/UtilHome.csp
        # IRIS REST endpoints (if configured):
        #   http://localhost:52773/your-endpoint

      # ---------------------------------------------------------
      # 6. Playwright (tests assume all ports are live)
      # ---------------------------------------------------------
      - name: Install Playwright
        run: |
          npm install -D @playwright/test
          npx playwright install --with-deps

      - name: Run Playwright tests
        run: |
          npx playwright test
        # Tests may hit:
        #   http://localhost:5000  (Flask)
        #   http://localhost:3000  (Nuxt)
        #   http://localhost:8000  (FastAPI submodule)
        #   http://localhost:52773 (IRIS CE)
```

## ngrok

```text
.plan
    Reproducibility
        CI environments eliminate drift across machines.
        All versions of Python, Node, IRIS CE, Playwright browsers, and dependencies are pinned.
        Every contributor receives the same execution graph without relying on local OS differences.

    Onboarding_Speed
        Developers do not install Python, Node, Nuxt, Flask, FastAPI, IRIS CE, Docker, or browsers.
        CI runs the entire stack automatically after a clone and push.
        This reduces onboarding friction and improves contributor success rates.

    Cross_Service_Integration
        CI reliably starts Flask on port 5000, Nuxt on port 3000, FastAPI on port 8000, and IRIS CE on port 52773.
        Localhost setups rarely run four services simultaneously with consistent port mapping.
        CI guarantees reachability, startup order, isolation, and logging for all services.

    Browser_Automation_Reliability
        Playwright uses native headless browsers bundled with the framework.
        CI avoids mismatched Chrome versions, mismatched drivers, GPU issues, and OS-specific quirks.
        Tests become deterministic, stable, and cross-platform.

    IRIS_Container_Consistency
        IRIS CE runs in a clean container with fixed ports and a fixed version.
        CI ensures consistent REST endpoint availability and consistent Management Portal behavior.
        Local IRIS setups require Docker Desktop, correct memory allocation, and manual configuration.

    Works_On_My_Machine_Elimination
        CI produces identical builds, identical test results, identical dependency graphs, and identical environment variables.
        Localhost setups produce inconsistent results due to OS differences, background processes, and version drift.

    Documentation_Via_Code
        The workflow itself documents ports, directory structure, submodule usage, service startup order, dependency installation, and test orchestration.
        This is superior to external documentation that developers may misinterpret.

    Submodule_Correctness
        CI guarantees submodule correctness because:
            CI always runs "git submodule update --init --recursive" during workflow execution.
            CI always checks out the exact commit recorded in the parent repository.
            CI never forgets to update submodules, unlike local machines where developers may skip initialization.
            CI ensures the FastAPI submodule is always at the correct version, preventing stale or mismatched API behavior.
            CI enforces deterministic dependency resolution for the submodule, eliminating local drift.

    Ngrok_GitHub_Actions_Hosts_File
        Ngrok provides a secure outbound tunnel from the CI runner to a public URL.
        GitHub Actions runners are inbound-isolated, so ngrok is the only safe way to expose CI services to a browser.
        A local hosts file can map a friendly name to the ngrok URL, improving developer ergonomics.
        This pattern allows developers to preview Airflow, Flask, Nuxt, FastAPI, or IRIS CE running inside CI without installing them locally.
        The hosts file affects only the developer’s machine, preserving CI isolation and security.
        CI remains the authoritative environment, while ngrok provides controlled visibility for debugging and developer relations workflows.
```


## CFML to ObjectScript
```
You asked for a lossless reproduction of the original content in .plan form while preserving the original hierarchy, ordering, and whitespace semantics as closely as possible, rather than converting it into a summarized ontology.

.plan

    If you assume

        Lucee/CFML uses only application scope as the persistence mechanism

    then the conceptual distance to ObjectScript becomes much smaller.

    At that point, both environments are essentially:

        Object graph
        +
        Process-wide shared memory
        +
        Lookup by key
        +
        Runtime mutation

    rather than

        Object graph
        +
        Relational database
        +
        Object persistence

    Application scope ~= a global

        CFML/Lucee:

            application.users[123] = {
                name = "Alice"
            };

        ObjectScript:

            Set ^Users(123,"Name")="Alice"

        Conceptually both are:

            persistent-ish key/value storage
            shared across requests
            indexed by arbitrary keys
            globally accessible

        The biggest difference is that:

            application scope
                = tree of CFML values in memory

            ^global
                = sparse multidimensional tree stored by database engine

    Structures map surprisingly well

        CFML:

            application.store = {
                customers = {
                    1 = {
                        name = "Alice"
                    }
                }
            };

        ObjectScript:

            Set ^Store("Customers",1,"Name")="Alice"

        Both naturally become:

            root
             -> collection
                -> id
                   -> attribute

        A CFML developer who already thinks in nested structures often understands globals far faster than a Java developer.

    CFCs resemble persistent classes

        CFML:

            component {

                property name="id";
                property name="name";

            }

        ObjectScript:

            Class Customer
            {
            Property Id As %Integer;
            Property Name As %String;
            }

        The class definitions are doing almost the same job.

        The difference is what happens afterward.

        CFML application-scope persistence:

            application.customers[id] = customer;

        ObjectScript persistence:

            Do customer.%Save()

        The save operation is built into the platform rather than manually managing a structure.

    Application scope resembles globals more than Java collections

        Java developers tend to think:

            Object
             -> ORM
                -> Database row

        CFML developers using application scope often think:

            Object
             -> Shared structure
                -> Lookup key

        That second model is extremely close to how many ObjectScript applications are designed.

        For example:

        CFML

            application.inventory["books"]["123"] = {
                title = "Test"
            };

        ObjectScript

            Set ^Inventory("books","123","Title")="Test"

        Both are effectively traversing a hierarchical tree.

    Sparse arrays are the biggest overlap

        Many CFML developers use structures as sparse trees:

            application.data["a"]["b"]["c"] = "x";

        ObjectScript globals are fundamentally sparse trees:

            Set ^Data("a","b","c")="x"

        This is arguably the closest conceptual match between the platforms.

        The difference is that ObjectScript globals:

            survive process restarts
            are transaction-aware
            are journaled
            are indexed on disk
            support enormous trees

        while application scope usually exists only in server memory.

    Locking comparison

        CFML application scope:

            lock scope="application" {
                application.counter++;
            }

        ObjectScript:

            Lock +^Counter
            Set ^Counter=^Counter+1
            Lock -^Counter

        The mental model is nearly identical:

            acquire lock
            update shared state
            release lock

    Querying data

        A large application-scope structure often leads to code like:

            for(id in application.users) {
                if(application.users[id].status == "active") {
                    ...
                }
            }

        ObjectScript often does:

            Set id=""
            For {
                Set id=$Order(^Users(id))
                Quit:id=""
                Continue:^Users(id,"Status")'="active"
            }

        Again the data access patterns are remarkably similar.

    Closest equivalences

        CFML/Lucee                    ObjectScript

        application                  ^Global

        struct                       multidimensional global

        cfc                          class

        application lock             LOCK command

        structKeyExists()            $Data()

        structDelete()               Kill

        application cache tree       global tree

        for-in struct traversal      $Order()

        shared memory                process-visible global data

    Revised similarity ranking

        Java                         85%
        Apex                         80%
        CFML/Lucee (application-only) 80%
        Haxe                         75%
        ActionScript 3               65%
        ActionScript 2               50%

        In fact, a Lucee developer who heavily uses:

            application.foo.bar.baz

        may find globals (^foo("bar","baz")) more intuitive than a typical Java developer does,

        because both systems encourage thinking in terms of a shared hierarchical tree rather than tables, rows, and ORM entities.

    The major remaining gap is that

        application scope
            = shared memory

        whereas

        globals
            = shared memory abstraction
            + persistence engine
            + transaction manager
            + storage engine
            + indexing system

        Therefore a global is not merely shared memory.

        It is the native storage engine itself.
```

## M-Routines to ObjectScript to Embedded Python
```
.plan

    topic
        intersystems_recommended_migration_path

    historical_evolution

        original_state

            m_routines

            globals

            procedural_design

            direct_global_access

            screenmanagers
                roll_and_scroll
                terminal_ui
                character_ui

        transitional_state

            objectscript

            classes

            methods

            encapsulation

            persistent_classes

            sql_projection

            object_access

        modern_state

            interoperability

            restful_services

            production_frameworks

            persistent_objects

            sql_access

            objectscript

            python_integration

            embedded_python

    legacy_migration_path

        stage_1

            mumps

                routine

                    label

                        goto
                        do
                        quit

                direct_global_references

                    ^patient
                    ^order
                    ^billing

        stage_2

            introduce_objectscript_syntax

                methods

                classmethods

                properties

                classes

            goal

                preserve_existing_globals

                improve_maintainability

        stage_3

            encapsulate_global_access

                before

                    application
                        directly_reads
                            globals

                after

                    application
                        calls
                            methods

                    methods
                        manipulate
                            globals

            objective

                separate_storage_from_logic

        stage_4

            introduce_persistent_classes

                global_structure

                    becomes

                        storage_definition

                object_access

                    becomes

                        preferred_api

            migration

                direct_global_navigation

                    ->
                object_navigation

        stage_5

            introduce_sql_projection

                classes

                    projected_as_tables

                globals

                    projected_as_rows

            benefit

                object_access

                sql_access

                same_storage

        stage_6

            introduce_framework_services

                csp

                zen

                zen_reports

                interoperability

                productions

                rest

        resulting_architecture

            classes

            persistent_objects

            sql

            interoperability

            globals_hidden_behind_abstractions

    modern_migration_path

        starting_point

            legacy_objectscript_application

                direct_global_references

                procedural_methods

                large_routines

                sparse_class_usage

        stage_1

            identify_storage_model

                globals

                persistent_classes

                sql_tables

        stage_2

            preserve_storage

                globals_remain_authoritative

            recommendation

                avoid_restructuring_storage_first

        stage_3

            create_class_abstractions

                global_access

                    moved_into

                        classes

                goal

                    isolate_storage_logic

        stage_4

            convert_procedural_code

                routine_entrypoints

                    ->
                classmethods

                utility_routines

                    ->
                utility_classes

        stage_5

            introduce_persistent_classes

                for_entities

                    patient

                    order

                    encounter

                    invoice

            recommendation

                interact_through_objects

                not_through_raw_globals

        stage_6

            expose_sql_projection

                reporting

                analytics

                ad_hoc_queries

        stage_7

            expose_service_interfaces

                rest

                interoperability_productions

                interoperability_business_services

                interoperability_business_processes

                interoperability_business_operations

        stage_8

            introduce_embedded_python

                where_appropriate

            recommendation

                keep_storage_in_iris

                keep_authoritative_data_in_globals

                use_python_for_specialized_logic

        resulting_architecture

            iris_database

                remains_system_of_record

            globals

                remain_storage_engine

            classes

                become_primary_programming_model

            sql

                becomes_access_model

            services

                become_integration_model

    intersystems_best_practice_arc

        oldest

            m_routines
                +
            direct_globals

        preferred_transition

            objectscript_classes
                +
            encapsulation

        preferred_destination

            persistent_classes
                +
            sql_projection
                +
            interoperability
                +
            service_interfaces

    key_principle

        intersystems_generally_does_not_recommend

            abandoning_globals

        intersystems_generally_recommends

            hiding_globals_behind

                classes

                persistent_objects

                sql_projections

                service_interfaces

        therefore

            the_migration

                from_legacy_objectscript

            is_not

                globals
                    ->
                no_globals

            but

                exposed_globals
                    ->
                abstracted_globals

    concise_summary

        legacy_path

            routines
                ->
            objectscript
                ->
            persistent_classes
                ->
            sql_projection
                ->
            interoperability

        modern_path

            legacy_globals
                ->
            encapsulation
                ->
            persistent_classes
                ->
            sql_projection
                ->
            service_interfaces
                ->
            embedded_python_when_needed

        destination

            same_storage_engine

            better_abstractions

            fewer_direct_global_references
```

## Healthcare Application Developer
```
Learn M syntax
        ↓
Learn globals
        ↓
Learn ObjectScript
        ↓
Learn Caché architecture
        ↓
Learn HL7 v2
        ↓
Learn FHIR<->CDA Interop (https://www.youtube.com/watch?v=Sf4s6_f7aOQ)
        ↓
Healthcare integration role
        ↓
Epic sponsorship
        ↓
Epic certification
```

## FHIR to Resource Patient Management System

| Color | Class | RPMS Module | RPMS Entity | FHIR Resource | FHIR Element(s) | RPMS Field(s) | Notes |
|---------|---------|---------|---------|---------|---------|---------|---------|
| `#005A9C` | DIRECT | Patient Registry | Patient | Patient | id | patient_id | 1:1 mapping |
| `#005A9C` | DIRECT | Patient Registry | Patient | Patient | name.given | first_name | 1:1 mapping |
| `#005A9C` | DIRECT | Patient Registry | Patient | Patient | name.family | last_name | 1:1 mapping |
| `#005A9C` | DIRECT | Patient Registry | Patient | Patient | birthDate | birth_date | 1:1 mapping |
| `#005A9C` | DIRECT | Patient Registry | Patient | Patient | gender | gender | 1:1 mapping |
| `#8A3B00` | DERIVED | Patient Registry | Patient | Patient | identifier[] | mrn | identifier selection rules |
| `#005A9C` | DIRECT | Staffing | Staff | Practitioner | id | staff_id | 1:1 mapping |
| `#8A3B00` | DERIVED | Staffing | Staff | PractitionerRole | specialty | specialty | terminology normalization |
| `#8A3B00` | DERIVED | Staffing | Staff | PractitionerRole | organization | department | organization lookup |
| `#005A9C` | DIRECT | Scheduling | Appointment | Appointment | id | appointment_id | 1:1 mapping |
| `#005A9C` | DIRECT | Scheduling | Appointment | Appointment | start | start_time | 1:1 mapping |
| `#005A9C` | DIRECT | Scheduling | Appointment | Appointment | end | end_time | 1:1 mapping |
| `#005A9C` | DIRECT | Scheduling | Appointment | Appointment | status | status | 1:1 mapping |
| `#8A3B00` | DERIVED | Scheduling | Appointment | Appointment.participant | Patient reference | patient_id | reference resolution |
| `#8A3B00` | DERIVED | Scheduling | Appointment | Appointment.participant | Practitioner reference | provider_id | reference resolution |
| `#005A9C` | DIRECT | Admissions | Visit | Encounter | id | visit_id | 1:1 mapping |
| `#005A9C` | DIRECT | Admissions | Visit | Encounter | subject | patient_id | 1:1 mapping |
| `#005A9C` | DIRECT | Admissions | Visit | Encounter.period.start | admission_date | 1:1 mapping |
| `#005A9C` | DIRECT | Admissions | Visit | Encounter.period.end | discharge_date | 1:1 mapping |
| `#8A3B00` | DERIVED | Admissions | Visit | Encounter.class | visit_type | code translation |
| `#005A9C` | DIRECT | Pharmacy | Prescription | MedicationRequest | id | prescription_id | 1:1 mapping |
| `#005A9C` | DIRECT | Pharmacy | Prescription | MedicationRequest | subject | patient_id | 1:1 mapping |
| `#8A3B00` | DERIVED | Pharmacy | Prescription | MedicationRequest | medication[x] | medication | reference expansion |
| `#8A3B00` | DERIVED | Pharmacy | Prescription | MedicationRequest | dosageInstruction | dosage | normalization required |
| `#005A9C` | DIRECT | Laboratory | Lab Result | Observation | id | result_id | 1:1 mapping |
| `#8A3B00` | DERIVED | Laboratory | Lab Result | Observation.code | test_name | terminology mapping |
| `#005A9C` | DIRECT | Laboratory | Lab Result | Observation.valueQuantity.value | value | value | 1:1 mapping |
| `#005A9C` | DIRECT | Laboratory | Lab Result | Observation.valueQuantity.unit | unit | unit | 1:1 mapping |
| `#005A9C` | DIRECT | Laboratory | Lab Result | Observation.effectiveDateTime | result_date | 1:1 mapping |
| `#005A9C` | DIRECT | Equipment | Equipment | Device | id | equipment_id | 1:1 mapping |
| `#005A9C` | DIRECT | Equipment | Equipment | Device | serialNumber | serial_number | 1:1 mapping |
| `#005A9C` | DIRECT | Equipment | Equipment | Device | manufacturer | manufacturer | 1:1 mapping |
| `#8A3B00` | DERIVED | Equipment | Equipment | Device.location | location | lookup required |
| `#006B3C` | ENRICHED | Resource Management | Bed | Location | id | bed_id | custom hierarchy required |
| `#006B3C` | ENRICHED | Resource Management | Bed | Encounter.location | occupancy_status | operational logic |
| `#006B3C` | ENRICHED | Resource Management | Room | Location | partOf | room_id | hierarchy traversal |
| `#006B3C` | ENRICHED | Resource Management | Ward | Location | partOf | ward_id | hospital-specific model |
| `#006B3C` | ENRICHED | Resource Management | Staff Assignment | PractitionerRole | practitioner | assigned_staff | scheduling engine |
| `#006B3C` | ENRICHED | Resource Management | Shift | Schedule + Slot | start/end | shift_window | staffing rules |
| `#7A0019` | RPMS ONLY | Resource Management | Bed Cleaning Queue | None | None | queue tables | no FHIR equivalent |
| `#7A0019` | RPMS ONLY | Equipment | Maintenance Schedule | None | None | maintenance tables | no FHIR equivalent |
| `#7A0019` | RPMS ONLY | Operations | Occupancy Forecast | None | None | forecast tables | analytics derived |
| `#7A0019` | RPMS ONLY | Scheduling | Waitlist | None | None | waitlist tables | operational feature |
| `#7A0019` | RPMS ONLY | Operations | Capacity Planning | None | None | planning tables | analytics feature |
| `#7A0019` | RPMS ONLY | Inventory | Consumables | None | None | inventory tables | not represented in core FHIR |

### Legend

| Color | Class | Meaning | Render Example |
|---------|---------|---------|---------|
| `#005A9C` | DIRECT | Direct FHIR -> RPMS field mapping with little or no transformation | Patient.id -> patient_id |
| `#8A3B00` | DERIVED | Mapping requires lookup, terminology translation, normalization, or reference resolution | Encounter.class -> visit_type |
| `#006B3C` | ENRICHED | FHIR provides partial data; RPMS business logic must enrich the model | Location -> Bed / Ward hierarchy |
| `#7A0019` | RPMS ONLY | No corresponding FHIR resource or element; RPMS owns the data model | Maintenance Schedule |

### Accessible Palette

| Hex | Foreground | Intended Meaning |
|---------|---------|---------|
| `#005A9C` | Dark Blue | Direct mappings |
| `#8A3B00` | Dark Orange-Brown | Derived mappings |
| `#006B3C` | Dark Green | Enriched mappings |
| `#7A0019` | Dark Burgundy | RPMS-only concepts |

## All SQL
Component
  SQLite
    - local cache
    - offline mode
    - desktop/mobile storage

  PostgreSQL
    - system of record
    - reporting
    - workflow
    - project management
    - documentation
    - API-facing views

  PostgREST
    - REST API generation
    - role-based access
    - view exposure
    - aggregation endpoints
    - joins without custom backend code

  InterSystems IRIS
    - interoperability
    - FHIR
    - HL7
    - analytics
    - vector search
    - hierarchical data
    - integration engine


Snowflake
  IRIS analytics
  PostgreSQL materialized views
  PostgREST API layer

Databricks
  PostgreSQL views
  IRIS analytics
  PostgREST endpoints

Data Pipelines
  IRIS interoperability productions
  PostgreSQL staging tables
  PostgREST monitoring views

Redshift
  PostgreSQL analytical schemas
  PostgreSQL materialized views
  PostgREST access

Vector Databases
  IRIS Vector Search
  pgvector
  PostgREST similarity-search endpoints

Infrastructure as Code
  PostgreSQL configuration tables
  PostgREST configuration APIs

Jira
  PostgreSQL tables
  PostgreSQL workflow views
  PostgREST CRUD APIs

Confluence
  PostgreSQL content tables
  PostgreSQL search views
  PostgREST content APIs

IRIS
  HL7
  FHIR
  integration
  patient data

PostgreSQL
  operational reporting
  workflow
  project tracking
  documentation

PostgREST
  REST APIs
  dashboards
  low-code integration

SQLite
  offline synchronization
  local cache

### Data Engineer with pure SQL
```
Snowflake     -> PostgreSQL views + IRIS analytics
Databricks    -> PostgreSQL views + IRIS analytics
Redshift      -> PostgreSQL
Vector DB     -> pgvector or IRIS Vector Search
Jira          -> PostgreSQL + PostgREST
Confluence    -> PostgreSQL + PostgREST
Data Pipeline -> IRIS Interoperability
API Platform  -> PostgREST
Offline Apps  -> SQLite
```

```
table
  -> authoritative data

view
  -> business rule

PostgREST endpoint
  -> integration surface

IRIS production
  -> enterprise workflow
```