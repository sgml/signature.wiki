## DBA and Machine Learning Impedence Mismatch
```
┌────────────────────────────────┐      ┌────────────────────────────────┐
│   POSTGRES CLUSTER UPGRADES    │      │        MACHINE LEARNING        │
│ (Deterministic, Scripted DBA)  │      │ (Probabilistic, Data-Driven)   │
└──────────────┬─────────────────┘      └───────────────┬────────────────┘
               │                                         │
               │  NEEDS EXACTNESS                        │  LEARNS PATTERNS
               ▼                                         ▼
      ┌────────────────────────┐               ┌────────────────────────────┐
      │ Precise Commands       │               │ Statistical Predictions     │
      │ pg_upgrade, scripts    │               │ “Most likely…”             │
      └───────────┬────────────┘               └────────────┬──────────────┘
                  │                                         │
                  │  NEEDS ORDERED STEPS                    │  NO FIXED ORDER
                  ▼                                         ▼
      ┌────────────────────────┐               ┌────────────────────────────┐
      │ Step-by-Step Workflow  │               │ Pattern Recognition         │
      │ Backup → Stop → Upgrade│               │ No guaranteed sequence      │
      └───────────┬────────────┘               └────────────┬──────────────┘
                  │                                         │
                  │  NEEDS SAFETY & INVARIANTS              │  CAN MAKE ERRORS
                  ▼                                         ▼
      ┌────────────────────────┐               ┌────────────────────────────┐
      │ Data Integrity Rules   │               │ Outliers & Wrong Outputs   │
      │ ACID, constraints      │               │ Misclassification, drift   │
      └───────────┬────────────┘               └────────────┬──────────────┘
                  │                                         │
                  │  NEEDS REPEATABILITY                    │  OUTPUT VARIES
                  ▼                                         ▼
      ┌────────────────────────┐               ┌────────────────────────────┐
      │ Deterministic Results  │               │ Probabilistic Behavior     │
      │ Same upgrade each time │               │ Depends on training data   │
      └───────────┬────────────┘               └────────────┬──────────────┘
                  │                                         │
                  └──────────────────────┬──────────────────┘
                                         ▼
                     ┌────────────────────────────────────┐
                     │   IMPEDANCE MISMATCH: DB UPGRADES  │
                     │   REQUIRE EXACT, SAFE, REPEATABLE  │
                     │   STEPS; ML PRODUCES VARIABLE,     │
                     │   DATA-DRIVEN OUTPUTS THAT CHANGE  │
                     └────────────────────────────────────┘
```

## Cooking and Machine Learning Impedence Mismatch
```
┌──────────────────────────────┐      ┌────────────────────────────────┐
│        COOKING RECIPES       │      │        MACHINE LEARNING        │
│   (Exact, Repeatable Steps)  │      │   (Patterns, Probabilities)    │
└──────────────┬───────────────┘      └───────────────┬────────────────┘
               │                                       │
               │  NEEDS PRECISION                      │  LEARNS FROM DATA
               ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Exact Measurements │                 │ Statistical Estimates       │
      │ 1 cup = 1 cup      │                 │ “Most likely…”             │
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                │  NEEDS ORDER                          │  FINDS PATTERNS
                ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Step-by-Step Logic │                 │ Pattern Recognition         │
      │ Step 1 → Step 2    │                 │ No fixed sequence           │
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                │  NEEDS SAFETY                         │  CAN MAKE MISTAKES
                ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Food Safety Rules  │                 │ Outliers & Errors           │
      │ Temps, timing      │                 │ Wrong predictions           │
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                │  NEEDS REPEATABILITY                  │  OUTPUT VARIES
                ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Deterministic      │                 │ Probabilistic              │
      │ Same result each time│               │ Depends on training data   │
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                └──────────────────────┬────────────────┘
                                       ▼
                     ┌────────────────────────────────────┐
                     │   IMPEDANCE MISMATCH: RECIPES NEED │
                     │   CLEAR, EXACT INSTRUCTIONS; ML    │
                     │   PRODUCES VARIABLE, DATA-DRIVEN   │
                     │   OUTPUT THAT CAN CHANGE OVER TIME │
                     └────────────────────────────────────┘
```

## LLM Impedence Mismatch
```
┌──────────────────────────────┐      ┌────────────────────────────────┐
│        COOKING RECIPES       │      │        LARGE LANGUAGE MODELS   │
│     (Clear, Exact, Repeatable)│      │   (Probabilistic, Variable Output)│
└──────────────┬───────────────┘      └───────────────┬────────────────┘
               │                                       │
               │  NEEDS PRECISION                      │  GENERATES VARIATION
               ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Exact Measurements │                 │ Token Sampling Variability │
      │ 1 tsp = 1 tsp      │                 │ “1 tsp” → “a pinch” → “1 T”│
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                │  NEEDS ORDER                          │  MAY REORDER STEPS
                ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Step-by-Step Logic │                 │ Language Rearrangement     │
      │ Step 1 → Step 2    │                 │ “Mix first…” vs “Heat first”│
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                │  NEEDS SAFETY                         │  CAN PRODUCE OUTLIERS
                ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Food Safety Rules  │                 │ Statistical Anomalies       │
      │ Temps, timing      │                 │ 900°F, raw chicken steps    │
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                │  NEEDS REPEATABILITY                  │  OUTPUT CHANGES EACH RUN
                ▼                                       ▼
      ┌────────────────────┐                 ┌────────────────────────────┐
      │ Deterministic      │                 │ Probabilistic              │
      │ Same result each time│               │ Drift, randomness          │
      └─────────┬──────────┘                 └────────────┬──────────────┘
                │                                       │
                └──────────────────────┬────────────────┘
                                       ▼
                     ┌────────────────────────────────────┐
                     │   IMPEDANCE MISMATCH: RECIPES NEED │
                     │   STABLE, EXACT INSTRUCTIONS; LLMs │
                     │   PRODUCE VARIABLE, PROBABILISTIC  │
                     │   TEXT THAT CAN CHANGE EACH RUN    │
                     └────────────────────────────────────┘

```

## LLM Impedance Mismatches
```
<opml version="2.0">
  <head>
    <title>LLM Impedance Mismatches Example Based Apache httpd Hardening With XML Comments And CDATA Examples</title>
  </head>
  <body>

    <outline text="Deterministic Configuration vs Probabilistic Output">
      <!-- Apache hardening requires exact reproducible directives. LLM output varies because token sampling is probabilistic. -->
      <outline text="Hardening requires exact reproducible directives"/>
      <outline text="LLM may output different Header directives across runs"/>
      <outline text="Example">
        <![CDATA[
Run 1:
  Header always set X-Frame-Options "DENY"

Run 2:
  Header set X-Frame-Options "SAMEORIGIN"

Impact:
  Both appear valid, but only one matches the intended security policy.
        ]]>
      </outline>
      <outline text="[Deterministic systems](ca://s?q=explain_llm_determinism_mismatch)"/>
    </outline>

    <outline text="Grounded Security Meaning vs Pattern Matching">
      <!-- LLM does not understand security impact. It may output patterns that look correct but violate security goals. -->
      <outline text="LLM does not understand security impact"/>
      <outline text="Example">
        <![CDATA[
Correct directive:
  Options -Indexes

Incorrect but plausible directive:
  Options None

Impact:
  The second disables more features than intended and may break site functionality.
        ]]>
      </outline>
      <outline text="Pattern match may produce secure or broken config"/>
      <outline text="[Grounded meaning](ca://s?q=explain_llm_symbol_grounding_issue)"/>
    </outline>

    <outline text="Executable Reasoning vs Descriptive Simulation">
      <!-- Apache validation requires running apachectl -t. LLM can only describe likely outcomes, not test them. -->
      <outline text="LLM cannot run apachectl -t"/>
      <outline text="Example">
        <![CDATA[
LLM output:
  "This configuration should work."

Actual server output:
  Invalid command 'Header', perhaps misspelled or defined by a module
  not included in the server configuration

Impact:
  LLM cannot detect missing modules or syntax errors.
        ]]>
      </outline>
      <outline text="[Executable reasoning](ca://s?q=explain_llm_runtime_analysis_limitation)"/>
    </outline>

    <outline text="Formal Semantics vs Flexible Language">
      <!-- Apache directives have strict syntax rules. LLM language generation is flexible and may violate exact semantics. -->
      <outline text="Apache directives require strict syntax"/>
      <outline text="Example">
        <![CDATA[
LLM output:
  Header always set Content-Security-Policy "default-src 'self'"

Problem:
  Incorrect quoting or escaping may cause Apache to reject the directive.

Impact:
  Security header fails to load, reducing protection.
        ]]>
      </outline>
      <outline text="[Formal semantics](ca://s?q=explain_llm_formal_semantics_mismatch)"/>
    </outline>

    <outline text="State Management vs Stateless Tokens">
      <!-- Hardening requires consistent cross-file constraints. LLM has no internal state and may contradict earlier rules. -->
      <outline text="LLM cannot maintain cross-file constraints"/>
      <outline text="Example">
        <![CDATA[
Earlier requirement:
  Disable PHP entirely.

Later LLM suggestion:
  php_admin_value upload_max_filesize 10M

Impact:
  LLM contradicts earlier constraints because it cannot track state across steps.
        ]]>
      </outline>
      <outline text="[State management](ca://s?q=explain_llm_statefulness_mismatch)"/>
    </outline>

    <outline text="Tool Execution vs Textual Imitation">
      <!-- Hardening depends on real module inspection. LLM can only guess based on patterns, not actual server state. -->
      <outline text="LLM cannot inspect actual enabled modules"/>
      <outline text="Example">
        <![CDATA[
LLM guess:
  mod_ssl, mod_rewrite, mod_headers

Actual server:
  mod_proxy, mod_proxy_http, mod_security2

Impact:
  Hardening steps may be incorrect because module presence is misidentified.
        ]]>
      </outline>
      <outline text="[Tool execution](ca://s?q=explain_llm_tool_execution_mismatch)"/>
    </outline>

    <outline text="Safety Invariants vs Rare Outliers">
      <!-- Security requires zero mistakes. LLMs occasionally produce dangerous low-probability errors. -->
      <outline text="Security requires zero mistakes"/>
      <outline text="Example">
        <![CDATA[
LLM output:
  ProxyPass / http://backend/
  ProxyPassReverse / http://backend/

Missing:
  ProxyPreserveHost On
  RequestHeader set X-Forwarded-Proto "https"

Impact:
  TLS assumptions break and internal topology may leak.
        ]]>
      </outline>
      <outline text="[Safety invariants](ca://s?q=explain_llm_safety_constraint_mismatch)"/>
    </outline>

    <outline text="Precision Tasks vs Approximate Reasoning">
      <!-- SSL and TLS directives require exact values. LLMs approximate and may output subtly incorrect configurations. -->
      <outline text="Hardening requires exact SSLProtocol values"/>
      <outline text="Example">
        <![CDATA[
LLM output:
  SSLProtocol all -SSLv3

Required:
  SSLProtocol -all +TLSv1.2 +TLSv1.3

Impact:
  Weak protocols may remain enabled or strong ones may be omitted.
        ]]>
      </outline>
      <outline text="[Precision tasks](ca://s?q=explain_llm_precision_mismatch)"/>
    </outline>

    <outline text="Extended Coherence vs Context Limits">
      <!-- Hardening guides are long and interconnected. LLM context windows are finite and lose earlier constraints. -->
      <outline text="LLM may forget earlier constraints in long guides"/>
      <outline text="Example">
        <![CDATA[
Earlier rule:
  Only use mod_security rulesets A and B.

Later LLM suggestion:
  Enable ruleset C.

Impact:
  LLM loses track of earlier constraints due to context window limits.
        ]]>
      </outline>
      <outline text="[Extended coherence](ca://s?q=explain_llm_long_range_coherence_mismatch)"/>
    </outline>

    <outline text="Semantic Config Logic vs Surface Patterns">
      <!-- Apache rewrite logic requires semantic correctness. LLMs generate surface patterns that may miss required directives. -->
      <outline text="LLM cannot guarantee semantic correctness of rewrite rules"/>
      <outline text="Example">
        <![CDATA[
LLM output:
  RewriteCond %{REQUEST_URI} !^/health$
  RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [L,R=301]

Missing:
  RewriteEngine On

Impact:
  Rewrite rules fail or behave unpredictably due to missing context.
        ]]>
      </outline>
      <outline text="[Semantic code manipulation](ca://s?q=explain_llm_metaprogramming_mismatch)"/>
    </outline>

  </body>
</opml>
```

## Air Gap Tactics
```
  +------------------------------------------------------------------------------+
  | MACHINE A   (ML/AIs runs here -- NO internet / air-gapped)                   |
  | - THe ML/AIs do edits and generate template files, fully offline             |
  | - no command reaches the network; works only from local context              |
  +------------------------------------------------------------------------------+
                                        |
                            (1) produce files (offline)
                                        v
  +------------------------------------------------------------------------------+
  | COPY across the AIR GAP   (offline media only)                               |
  | - USB drive / one-time physical transfer; no live connection                 |
  | - carries:  *.py  *.md  config  ...                                          |
  +------------------------------------------------------------------------------+
                                        |
                            (2) carry across the gap
                                        v
  +------------------------------------------------------------------------------+
  | MACHINE(s) B (NO ML/AIs installed here)                                      |
  | - only receives the copied files and runs / builds / deploys them            |
  | - ML/AIs never execute on this or these                                      |
  +------------------------------------------------------------------------------+
                                        |
                            (3) set deny rules
                                        v
  +------------------------------------------------------------------------------+
  | RULES on MACHINE A  --  deny any command that uses the internet              |
  |   denied:                                                                    |
  |     curl  wget  nc  ssh  scp  ftp  telnet                                    |
  |     git                                                                      |
  |     apt | apt-get | brew | dnf   (package downloads)                         |
  |   match -> DENIED (never runs);  local-only commands -> ALLOWED              |
  +------------------------------------------------------------------------------+
```

## Semantic Web Timeline
```
+--------------------------------------------------------------------------------+
| RDF 1.0                                                                        |
| Pierre-Antoine Champin (Université de Lyon / LIRIS)                            |
| Niklas Lindström (Independent / W3C contributor)                               |
| Guus Schreiber (Vrije Universiteit Amsterdam)                                  |
| Yves Raimond (BBC Research)                                                    |
| Frank Manola (MITRE Corporation)                                               |
| Eric Miller (W3C Semantic Web Activity Lead)                                   |
| Brian McBride (HP Labs)                                                        |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| SPARQL 1.0                                                                     |
| Eric Prud’hommeaux (W3C)                                                       |
| Andy Seaborne (HP Labs)                                                        |
| Steve Harris (Garlik)                                                          |
| Lee Feigenbaum (Cambridge Semantics)                                           |
| Kendall Grant Clark (Clark & Parsia)                                           |
| Elias Torres (IBM)                                                             |
| Gregory Williams (RPI)                                                         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| SPARQL 1.1                                                                     |
| Eric Prud’hommeaux (W3C)                                                       |
| Andy Seaborne (HP Labs)                                                        |
| Steve Harris (Garlik)                                                          |
| Gregory Williams (RPI)                                                         |
| Thomas Pellissier Tanon (Wikimedia Foundation)                                 |
| Lee Feigenbaum (Cambridge Semantics)                                           |
| Kendall Grant Clark (Clark & Parsia)                                           |
| Elias Torres (IBM)                                                             |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| SHACL                                                                         |
| Holger Knublauch (TopQuadrant)                                                 |
| Dimitris Kontokostas (Leipzig University)                                      |
| Thomas Bergwinkl (Independent)                                                 |
| Yousouf Taghzouti (TopQuadrant)                                                |
| Jesse Wright (TopQuadrant)                                                     |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Jena / ARQ                                                                     |
| Andy Seaborne (HP Labs)                                                        |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Blazegraph                                                                     |
| SYSTAP Engineering Team                                                        |
| Bryan Thompson (SYSTAP)                                                        |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Wikidata Query Service                                                         |
| Wikimedia Foundation & Wikidata Community (Wikimedia Foundation)               |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Virtuoso                                                                       |
| Kingsley Idehen (OpenLink Software, Founder/CEO/CTO)                           |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Stardog                                                                        |
| Kendall Clark (Stardog / Clark & Parsia)                                       |
| Mike Grove (Stardog)                                                           |
| Evren Sirin (Stardog)                                                          |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| GraphDB                                                                        |
| Vassil Momtchev (Ontotext CTO)                                                 |
| Ontotext Engineering Team                                                      |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Amazon Neptune                                                                 |
| Eric Prud’hommeaux (W3C)                                                       |
| Andy Seaborne (HP Labs)                                                        |
| Steve Harris (Garlik)                                                          |
| Ruben Taelman (Ghent University)                                               |
| Gregory Williams (RPI)                                                         |
| Thomas Pellissier Tanon (Wikimedia Foundation)                                 |
| Lee Feigenbaum (Cambridge Semantics)                                           |
| Kendall Grant Clark (Clark & Parsia)                                           |
| Elias Torres (IBM)                                                             |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Neptune Streams                                                                |
| Eric Prud’hommeaux (W3C)                                                       |
| Andy Seaborne (HP Labs)                                                        |
| Steve Harris (Garlik)                                                          |
| Ruben Taelman (Ghent University)                                               |
| Gregory Williams (RPI)                                                         |
| Thomas Pellissier Tanon (Wikimedia Foundation)                                 |
| Lee Feigenbaum (Cambridge Semantics)                                           |
| Kendall Grant Clark (Clark & Parsia)                                           |
| Elias Torres (IBM)                                                             |
+--------------------------------------------------------------------------------+
```

```
+--------------------------------------------------------------------------------+
| Lucene                                                                         |
| Doug Cutting (Xerox PARC)                                                      |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Solr                                                                           |
| Yonik Seeley (CNET)                                                            |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| SolrCloud                                                                      |
| Mark Miller (Lucidworks)                                                       |
| Yonik Seeley (CNET / Lucidworks)                                               |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Elasticsearch                                                                  |
| Shay Banon (Independent)                                                       |
| Uri Boness (Elastic)                                                           |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Kibana                                                                         |
| Rashid Khan (Independent → Elastic)                                            |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Logstash                                                                       |
| Jordan Sissel (Independent → Elastic)                                          |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Beats Agents                                                                   |
| Monica Sarbu (Packetbeat Founder)                                              |
| Tudor Golubenco (Packetbeat Co‑Founder)                                        |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| OpenSearch                                                                     |
| OpenSearch Engineering Team                                                    |
| (Amazon + Community Contributors)                                              |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| OpenSearch k‑NN / Vector Search                                                |
| OpenSearch Engineering Team                                                    |
| (Amazon + Community Contributors)                                              |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| HNSW                                                                           |
| Yury Malkov (Yandex)                                                           |
| Dmitry Yashunin (Yandex)                                                       |
+--------------------------------------------------------------------------------+
```

```
+--------------------------------------------------------------------------------+
| Word2Vec                                                                       |
| Tomas Mikolov (Google)                                                         |
| Kai Chen (Google)                                                              |
| Greg Corrado (Google)                                                          |
| Ilya Sutskever (Google)                                                        |
| Jeff Dean (Google)                                                             |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| BERT                                                                           |
| Jacob Devlin (Google)                                                          |
| Ming-Wei Chang (Google)                                                        |
| Kenton Lee (Google)                                                            |
| Kristina Toutanova (Google)                                                    |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Sentence-BERT                                                                  |
| Nils Reimers (UKP Lab, TU Darmstadt)                                           |
| Iryna Gurevych (UKP Lab, TU Darmstadt)                                         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Universal Sentence Encoder                                                      |
| Tomas Mikolov (Google)                                                         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| DPR / ColBERT                                                                  |
| Tomas Mikolov (Google)                                                         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| FAISS                                                                          |
| Matthijs Douze (Facebook AI Research)                                          |
| Alexandr Guzhva (Facebook AI Research)                                         |
| Chengqi Deng (Facebook AI Research)                                            |
| Jeff Johnson (Facebook AI Research)                                            |
| Gergely Szilvasy (Facebook AI Research)                                        |
| Pierre-Emmanuel Mazaré (Facebook AI Research)                                  |
| Maria Lomeli (Facebook AI Research)                                            |
| Lucas Hosseini (Facebook AI Research)                                          |
| Hervé Jégou (Facebook AI Research)                                             |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Pinecone                                                                       |
| Edo Liberty (Yahoo → Amazon → Pinecone Founder)                                |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Milvus                                                                         |
| Zilliz Engineering Team                                                        |
| (Zilliz Vector Database Division)                                              |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Chroma                                                                         |
| ChromaDB Engineering Team                                                      |
| (ChromaDB Vector Store Division)                                               |
+--------------------------------------------------------------------------------+
```

```
+--------------------------------------------------------------------------------+
| Hybrid Semantic Retrieval                                                      |
| RDF/SPARQL/SHACL Authors (W3C, HP Labs, Garlik, IBM, Cambridge Semantics,      |
| Wikimedia Foundation, Ghent University, RPI, TopQuadrant, BBC Research, MITRE, |
| HP Labs, Vrije Universiteit Amsterdam, Université de Lyon / LIRIS)             |
| Neural Embedding Authors (Google, Facebook AI Research, UKP Lab, Yandex)       |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Neural-Symbolic Retrieval                                                      |
| Combined Contributions from:                                                   |
| Semantic Web Researchers (W3C, HP Labs, Garlik, IBM, Cambridge Semantics,      |
| Wikimedia Foundation, Ghent University, RPI, TopQuadrant, BBC Research, MITRE) |
| Vector Search Researchers (Google, Facebook AI Research, Yandex, Pinecone,     |
| Zilliz, ChromaDB)                                                              |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Vector-Augmented SPARQL                                                        |
| SPARQL Authors (W3C, HP Labs, Garlik, IBM, Cambridge Semantics, Wikimedia      |
| Foundation, Ghent University, RPI)                                             |
| Vector Search Authors (Google, Facebook AI Research, Yandex, Pinecone, Zilliz, |
| ChromaDB)                                                                      |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Embedding-Enhanced Knowledge Graphs                                            |
| Knowledge Graph Contributors (W3C, HP Labs, Garlik, IBM, Cambridge Semantics,  |
| Wikimedia Foundation, Ghent University, RPI, TopQuadrant, BBC Research, MITRE) |
| Embedding Contributors (Google, Facebook AI Research, UKP Lab, Yandex)         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Semantic Vector Stores                                                         |
| Combined Engineering Teams                                                     |
| (Neptune, Blazegraph, Virtuoso, Stardog, Ontotext, OpenSearch, Milvus, Chroma) |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Cross-Modal Retrieval                                                          |
| Multimodal Embedding Authors (Google, Facebook AI Research, UKP Lab)           |
| Semantic Web Authors (W3C, HP Labs, Garlik, IBM, Cambridge Semantics,          |
| Wikimedia Foundation, Ghent University, RPI)                                   |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Knowledge Graph + LLM Integration                                              |
| LLM Authors (Google, Facebook AI Research, UKP Lab, Yandex)                    |
| KG Authors (W3C, HP Labs, Garlik, IBM, Cambridge Semantics, Wikimedia          |
| Foundation, Ghent University, RPI, TopQuadrant, BBC Research, MITRE)           |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Retrieval-Augmented Generation (RAG)                                           |
| Vector Search Authors (Google, Facebook AI Research, Yandex, Pinecone, Zilliz, |
| ChromaDB)                                                                      |
| Knowledge Graph Authors (W3C, HP Labs, Garlik, IBM, Cambridge Semantics,       |
| Wikimedia Foundation, Ghent University, RPI, TopQuadrant, BBC Research, MITRE) |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Hybrid Indexing Systems                                                        |
| Search Stack Authors (Xerox PARC, CNET, Lucidworks, Elastic, Packetbeat,       |
| Amazon, OpenSearch Community)                                                  |
| Vector Stack Authors (Google, Facebook AI Research, Yandex, Pinecone, Zilliz,  |
| ChromaDB)                                                                      |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| End-to-End Semantic + Neural Pipelines                                         |
| Combined Contributions from:                                                   |
| Semantic Web (W3C, HP Labs, Garlik, IBM, Cambridge Semantics, Wikimedia        |
| Foundation, Ghent University, RPI, TopQuadrant, BBC Research, MITRE)           |
| Search/Indexing (Xerox PARC, CNET, Lucidworks, Elastic, Packetbeat, Amazon)    |
| Vector/LLM (Google, Facebook AI Research, UKP Lab, Yandex, Pinecone, Zilliz)   |
+--------------------------------------------------------------------------------+
```

```
+--------------------------------------------------------------------------------+
| Cross-Encoder Models                                                           |
| Nils Reimers (UKP Lab, TU Darmstadt)                                           |
| Iryna Gurevych (UKP Lab, TU Darmstadt)                                         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Bi-Encoder Models                                                              |
| Nils Reimers (UKP Lab, TU Darmstadt)                                           |
| Iryna Gurevych (UKP Lab, TU Darmstadt)                                         |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Dual Encoder Retrieval                                                          |
| Google Research Teams                                                           |
| (Neural Retrieval Division)                                                     |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Contrastive Embedding Models                                                   |
| Google Research Teams                                                           |
| Facebook AI Research Teams                                                      |
+--------------------------------------------------------------------------------+
.
+--------------------------------------------------------------------------------+
| Dense Passage Retrieval                                                         |
| Google Research Teams                                                           |
| (Neural Retrieval Division)                                                     |
+--------------------------------------------------------------------------------+
```

>Data preprocessing involves gathering and cleaning data, which is essential for any machine learning task.

> In new research accepted for publication in Chaos, they showed that improved predictions of chaotic systems like the Kuramoto-Sivashinsky equation become possible by hybridizing the data-driven, machine-learning approach and traditional model-based prediction. Ott sees this as a more likely avenue for improving weather prediction and similar efforts, since we don’t always have complete high-resolution data or perfect physical models. “What we should do is use the good knowledge that we have where we have it,” he said, “and if we have ignorance we should use the machine learning to fill in the gaps where the ignorance resides.”

>It simply doesn't have data about full moon variables in its training data, so a branching series of decisions likely leads to lesser outcomes

>LLMs are not Turing machines. They are approximations of Turing machines as designed by people who were trained as statisticians. Sometimes those approximations are pretty close. Sometimes they &hellip; hallucinate. 

>AI is trial and error gamified

>Machine learning is statistics gamified

>Deep learning is also highly susceptible to bias. When Google's facial recognition system was initially rolled out, for instance, it tagged many black faces as gorillas.

>AI can only do predictable things.

## Semantic Data and Human Readability Interoperability

### Diagram
```
            +----------------------+
            |                      |
            |     RDF Triples      |
            |  (subject–predicate– |
            |       object)        |
            |                      |
            +----------+-----------+
                       |
                       |
                       v
        +--------------+--------------+
        |                             |
        |       Microformats          |
        |  (HTML-embedded semantics)  |
        |                             |
        +--------------+--------------+
                       |
                       |
                       v
            +----------+-----------+
            |                      |
            |     LLM Agents       |
            |  (semantic reasoning |
            |   and provenance)    |
            |                      |
            +----------------------+

        Semantic Triangle: Meaning flows from structure (RDF),
        through markup (Microformats), into inference (LLMs).
```

### Example
```
<!--
  RDF triples, LLM agents, and Microformats form a semantic triangle:
  RDF expresses relationships as subject–predicate–object; Microformats embed those relationships in HTML;
  and LLMs use both to infer meaning, trace provenance, and surface symbolic lineage.
  Together, they enable reproducible overlays, ethical scaffolds, and inheritance logic for future operators.
-->

<!--
  Microformats are the most portable way to embed meaning directly into HTML.
  They do not require external schemas or tooling, making them ideal for long-term publishing,
  archival reuse, and citation-backed overlays that must survive across platforms and time.
-->

<!--
  Semantic markup gives LLM agents a structured way to understand relationships, ethics, and provenance.
  It turns raw HTML into machine-readable meaning, allowing agents to reason over lineage and symbolic mappings
  without guessing — essential for audit clarity and reproducible workflows.
-->

<div class="h-item">
  <span class="p-name">Hitopadesha</span>
  <span class="p-category">Discretion and Sacred Speech</span>
  <span class="dt-published">Book 1, Chapter 2</span>
  <a class="u-url" rel="opposes" href="#SellingPersonalData">Selling Personal Data</a>
</div>

<div class="h-item">
  <span class="p-name">Dharmashastra (Vasistha Dharma Sutra)</span>
  <span class="p-category">Household Sanctity and Ritual Privacy</span>
  <span class="dt-published">Chapter 4, Verse 4</span>
  <a class="u-url" rel="opposes" href="#SellingPersonalData">Selling Personal Data</a>
</div>

<div class="h-item">
  <span class="p-name">Execration Texts</span>
  <span class="p-category">Protective Silence and Ritual Containment</span>
  <span class="dt-published">Middle Kingdom, c. 1900 BCE, Ritual Fragment A</span>
  <a class="u-url" rel="opposes" href="#SellingExplicitness">Selling Explicitness</a>
</div>

<div class="h-item">
  <span class="p-name">Book of Proverbs</span>
  <span class="p-category">Quiet Wisdom and Honest Labor</span>
  <span class="dt-published">Proverbs 26:28</span>
  <a class="u-url" rel="opposes" href="#SellingAds">Selling Ads</a>
</div>

<div class="h-item">
  <span class="p-name">Analects of Confucius</span>
  <span class="p-category">Humble Conduct and Inner Virtue</span>
  <span class="dt-published">Book 1, Verse 3</span>
  <a class="u-url" rel="opposes" href="#SellingAds">Selling Ads</a>
</div>

<div class="h-item">
  <span class="p-name">Tao Te Ching</span>
  <span class="p-category">Hidden Power and Non-Action</span>
  <span class="dt-published">Chapter 18</span>
  <a class="u-url" rel="opposes" href="#SellingExplicitness">Selling Explicitness</a>
</div>

<div class="h-item">
  <span class="p-name">Plato's Republic</span>
  <span class="p-category">Guarded Knowledge and Philosophic Ascent</span>
  <span class="dt-published">Book VI, 504d–509c</span>
  <a class="u-url" rel="opposes" href="#SellingPersonalData">Selling Personal Data</a>
</div>
```

## Lost in Translation

| What People Do | What Might Go Wrong (Tech Stuff) | What Might Go Wrong (Fairness) | What Might Go Wrong (Work Stuff) |
|----------------|----------------------------------|----------------------------------|----------------------------------|
| Move data from special buildings to cloud computers | Things might slow down or cost more | You might not know where your data goes | You might need help from people outside your team |
| Make data easy for smart robots to read | It takes a lot of work to get it ready | Robots might miss important feelings or meaning | You might have to fix things again and again |
| Use robot-made stuff to teach more robots | Robots might copy mistakes | It gets hard to know who made what | It's tricky to check where things came from |

## Tabular Data
| Context | Cause of Table Resurgence | Human Benefit | LLM Limitations (specific user story) | Stack Overflow Tag URL |
|---------|---------------------------|---------------|---------------------------------------|------------------------|
| HTML Email | Inconsistent CSS support across clients | Reliable rendering | A user story: An LLM reads a nested "table" used for layout and mistakes decorative cells for actual data, producing a false "price list" from a newsletter. | https://stackoverflow.com/questions/tagged/html-email |
| Markdown Docs | Expansion into technical specs, wikis, notebooks | Portable, version-controlled structured data | A user story: An LLM reads a Markdown table where one header is "Notes" and interprets free-form text as structured values, misclassifying commentary as configuration. | https://stackoverflow.com/questions/tagged/markdown |
| Collaborative SaaS | Rise of grid-based apps (Smartsheet, Airtable, Notion databases) | Interactive spreadsheets as databases | A user story: An LLM reads an Airtable export where linked records are flattened, and assumes missing IDs mean "null values," misreporting project dependencies. | https://stackoverflow.com/questions/tagged/airtable |
| Technical Specs | Need for clear comparisons and normalization | Side-by-side clarity | A user story: An LLM reads a compatibility matrix but ignores footnotes outside the table, wrongly concluding a feature is universally supported. | https://stackoverflow.com/questions/tagged/specifications |
| LLM Bot | Reading structured tabular input directly | N/A (machine perspective) | A user story: An LLM reads a CSV with inconsistent headers ("OS", "Operating System") and treats them as separate fields, duplicating results in its output. | https://stackoverflow.com/questions/tagged/llm |

## What WOuld Jesus Do Hardware Requirements
- Minimal viable deployment recommendations and required component sizes
  - Shared baseline components (subtotal)
    - Translation corpora raw text per translation: 5 MB each; 7 translations → 35 MB (36,700,160 bytes)
    - Preprocessed token streams per translation: 2 MB each; 7 translations → 14 MB (14,680,064 bytes)
    - Alignment tables cross-translation: 10 MB (10,485,760 bytes)
    - Morphological lexica and tagging models per translation: 1 MB each; 7 → 7 MB (7,340,032 bytes)
    - Keyword dictionaries and canonical stems (merged): 2 MB (2,097,152 bytes)
    - Provenance and metadata: 4 MB (4,194,304 bytes)
    - Audit logs minimal rolling window (30 days, compressed): 5 MB (5,242,880 bytes)
    - Full-text search index (merged): 20 MB (20,971,520 bytes)
    - Named entity and theological ontology graph (compact): 10 MB (10,485,760 bytes)
    - Backup snapshot (one compressed copy): 50 MB (52,428,800 bytes)
    - Shared baseline subtotal: 157 MB (164,186,432 bytes)

  - Rules-only system (minimal viable host + component sizes)
    - Minimal host recommendation:
      - RAM: 1 GB
      - Disk: 500 MB for OS/tooling; 512 MB available for app data
    - Required components and sizes:
      - Rule definitions and decision trees (JSON/YAML): 2 MB (2,097,152 bytes)
      - Rule metadata, priority, provenance, test cases: 2 MB (2,097,152 bytes)
      - Keyword-to-rule mapping tables across translations: 5 MB (5,242,880 bytes)
      - Context category taxonomies and canonical tags: 1 MB (1,048,576 bytes)
      - Deterministic inference engine binary and runtime: 10 MB (10,485,760 bytes)
      - Rule execution trace logs per 1M interactions (compressed): 10 MB (10,485,760 bytes)
      - Rule explainability templates and static response library: 5 MB (5,242,880 bytes)
    - Rules-only total (shared baseline + rules stack): ~192 MB (200,885,824 bytes)
    - Summary table for rules-only
      - | Component                          | Size (Bytes)         |
      - |-----------------------------------|----------------------|
      - | Shared baseline subtotal          | 164,186,432 bytes    |
      - | Rules stack additional subtotal   | 36,699,392 bytes     |
      - | Total                             | 200,885,824 bytes    |

  - LLM-only system (minimal viable host + component sizes)
    - Minimal host recommendation (prototyping):
      - RAM: 16–32 GB
      - Disk: 100 GB for small weights/artifacts
    - Production host recommendation (medium/large):
      - Multi-node GPU cluster; 4–32 TB storage depending on redundancy
    - Required components and sizes (select production-grade items):
      - LLM model weights (distilled demonstrator prototype): 1.5 GB (1,610,612,736 bytes)
      - Production-grade model weights (7B class, compressed): 14 GB (15,011,466,752 bytes)
      - Large production model snapshot (70B class): 280 GB (300,647,710,720 bytes)
      - Tokenizer and vocab files: 50 MB (52,428,800 bytes)
      - Fine-tuning dataset artifacts (aligned multi-translation exemplars): 20 GB (21,474,836,480 bytes)
      - Embedding index for semantic search (FAISS or similar): 2 TB (2,199,023,255,552 bytes)
      - Per-prompt cached embeddings store (1M prompts ≈ 1 KB each): 1 GB (1,073,741,824 bytes)
      - Prompt templates and tuning configs: 5 MB (5,242,880 bytes)
      - Model provenance and checkpoints (3 rolling 70B checkpoints): 840 GB (901,943,132,160 bytes)
      - Runtime model serving container images and deps: 10 GB (10,737,418,240 bytes)
      - Inference logs and token-level provenance (30 days high fidelity): 200 GB (214,748,364,800 bytes)
      - Redundant backups of large artifacts (cold storage copies included in totals)
    - LLM-only totals (representative production envelope + shared baseline):
      - Production envelope (approx): ~12.6 TB (13,882,005,191,168 bytes)
      - Add shared baseline: 157 MB (164,186,432 bytes)
      - LLM-only total: ~12.6 TB (13,882,168,960,000 bytes)
    - Summary table for LLM-only
      - | Component                                | Size (Bytes)           |
      - |-----------------------------------------|------------------------|
      - | Shared baseline subtotal                | 164,186,432 bytes      |
      - | LLM production envelope (approx)        | 13,882,005,191,168 bytes |
      - | Total                                   | 13,882,168,960,000 bytes |

  - Hybrid rules + LLM system (minimal viable host + component sizes)
    - Minimal host recommendation:
      - Production-grade inference node(s); multi-node GPUs recommended
      - Storage: 4–32 TB depending on model and redundancy
    - Required components and sizes:
      - Shared baseline subtotal: 157 MB (164,186,432 bytes)
      - Rules stack additional subtotal: 36,699,392 bytes
      - Practical LLM inference stack (single large snapshot + embeddings): ~12.6 TB (13,882,005,191,168 bytes)
      - Combined hybrid total (shared + rules + LLM inference): ~12.60006 TB (13,882,231,141,056 bytes)
    - Summary table for hybrid
      - | Component                                | Size (Bytes)           |
      - |-----------------------------------------|------------------------|
      - | Shared baseline subtotal                | 164,186,432 bytes      |
      - | Rules stack additional subtotal         | 36,699,392 bytes       |
      - | LLM inference stack (practical)         | 13,882,005,191,168 bytes |
      - | Total                                   | 13,882,231,141,056 bytes |

### Localhost Experience

### Localhost pros of rule-based

- Predictable performance with minimal CPU usage
- Small disk footprint and easy backups
- Deterministic outputs for reproducible tests
- Easy to audit rules and trace decisions
- Runs offline without external dependencies
- Low memory requirements, fits on small devices
- Simple deployment: single binary or script
- Fast cold start and no model loading delay
- Transparent failure modes and graceful degradation
- Fine-grained control over privacy and data flow

### Localhost cons of LLM-based

- Very large model weights require heavy disk
- High RAM and GPU/CPU demands for inference
- Slow cold start due to model loading time
- Non-deterministic outputs complicate testing
- Harder to audit token-level decision provenance
- Complex dependency stack and containerization needs
- Increased attack surface for prompt injection locally
- Frequent checkpointing and backup burdens storage
- Licensing and weight distribution constraints offline
- Higher operational cost for power and cooling

## Copilot Instructions

### Repository Instruction File Documentation:

- URL: https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/configure-custom-instructions/add-repository-instructions-in-your-ide
- GitHub Instruction File: `.github/copilot-instructions.md`

## Child Psychology
* https://www.hackster.io/Fryden-Learning/ai-and-machine-learning-for-kids-2baa1f
* https://machinelearningforkids.co.uk/#!/worksheets
* https://www.commonsense.org/education/top-picks/best-coding-tools-for-middle-school
* https://www.stevemurch.com/machine-learning-ai-for-kids-resources/2018/12
* https://blog.ozobot.com/parenting/parents-can-explain-artificial-intelligence-machine-learning-kids/
* https://www.samplereality.com/2015/09/05/your-mistake-was-a-vital-strategy/
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6287292/
* https://www.pnas.org/content/105/13/5012
* https://scienceblogs.com/cognitivedaily/2009/04/29/do-we-reason-with-statistics-i
* https://datascience.aero/how-much-data-you-need/
* http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.878.1367&rep=rep1&type=pdf
* http://www.cogsci.ucsd.edu/~deak/cdlab/Publication/LietalTR2009.pdf

## Storytelling
>I think stories are what make us different from chimpanzees and Neanderthals. And if story-understanding is really where it’s at, we can’t understand our intelligence until we understand that aspect of it.

* http://nautil.us/issue/75/story/the-storytelling-computer
* http://people.csail.mit.edu/phw/index.html
* https://www.memoriesofpatrickwinston.com/
* https://phys.org/news/2017-12-arrow-relative-concept-absolute.html

## Recipe Creation
- Wash your hands with warm soapy water.
- Find a big bowl from the shelf.
- Put two cups of flour inside bowl.
- Add one cup of sugar to bowl.
- Drop one spoon of salt in bowl.
- Crack two eggs and stir them gently.
- Add one stick of butter, very soft.
- Mix everything until it looks like dough.
- Sprinkle chocolate chips all over the dough.
- Stir again with a big wooden spoon.
- Taste a tiny bit (ask grown-up first).
- Scoop dough into little round cookie balls.
- Put cookie balls on a baking tray.
- Ask grown-up to turn oven to hot.
- Wait while oven gets warm and ready.
- Put tray in oven with grown-up help.
- Set timer for fifteen minutes, not more.
- Dance around while cookies bake inside oven.
- Ding! Timer rings, cookies smell so yummy.
- Ask grown-up to take tray out carefully.
- Let cookies cool down before you eat.
- Share cookies with friends and say yay!
- Clean up crumbs and wash your hands.
- Say thank you to your baking helper.
- Save one cookie for later snack time.

## Obscurity
```
writers_editors:
  - name: "Walter Bagehot (New Zealand)"
    url: "https://www.economicshelp.org/blog/26107/economics/walter-bagehot/"

  - name: "Benjamin Constant (France)"
    url: "https://plato.stanford.edu/entries/constant/"

  - name: "Giuseppe Mazzini (Italy)"
    url: "https://spartacus-educational.com/ITmazzini.htm"

  - name: "Juan Pablo II (Poland)"
    url: "https://www.jstor.org/stable/10.5325/jjohnpajstud.4.2.0001"

  - name: "José Martí (Cuba)"
    url: "https://www.jstor.org/stable/30209112"
```

## Scaffolding
* https://www.forbes.com/sites/janakirammsv/2018/01/01/why-do-developers-find-it-hard-to-learn-machine-learning/#4237864f6bf6
* https://marutitech.com/problems-solved-machine-learning/
* https://www.linkedin.com/pulse/cat-teaching-computers-how-learn-mike-volpi/
* https://machinelearningmastery.com/youre-wrong-machine-learning-not-hard/
* https://www.robinwieruch.de/machine-learning-javascript-web-developers/
* https://law.vanderbilt.edu/files/archive/Judicial_Intuition.pdf
* http://www.r2d3.us/visual-intro-to-machine-learning-part-1/
* https://www.gamasutra.com/view/feature/130578/visual_finite_state_machine_ai_.php
* https://www.codeproject.com/Articles/1275031/Why-Real-Neurons-Learn-Faster
* https://www.quora.com/Is-there-a-way-to-use-Machine-Learning-to-predict-the-outcome-of-a-coin-toss
* https://medium.com/@davidllorente/nlg-technologies-artificial-intelligence-vs-rule-base-approach-cf8e9992461e
* https://medium.com/@davidllorente/automatic-natural-language-generation-the-new-normal-cd36ed8976de
* https://blog.wolfram.com/2010/11/30/how-to-win-at-coin-flipping/
* https://medium.com/@mikeharrisNY/the-heist-is-the-coin-toss-77ee4d870037
* https://docs.aws.amazon.com/silk/latest/developerguide/machine-learning.html

## Concepts
* https://openstax.org/details/books/principles-data-science
* https://developers.google.com/machine-learning/glossary/generative
* https://www.ai.mil/Lexicon/
* http://people.csail.mit.edu/phw/mit.html
* https://web.archive.org/web/20240923014939/https://media.licdn.com/dms/image/v2/D4E22AQGaPFklcD4qHg/feedshare-shrink_800/feedshare-shrink_800/0/1725535189735?e=1729728000&v=beta&t=oYF0O87cI6zVZS9F-rAF5A9V-nI13ScqS5IPsz2oA1o
* https://ml-cheatsheet.readthedocs.io/en/latest/nn_concepts.html
* https://www.sqlservercentral.com/articles/machine-learning-101-the-mathematics-of-an-artificial-neural-network-6
* http://inverseprobability.com/talks/notes/probabilistic-machine-learning.html
* https://www.frontiersin.org/articles/10.3389/fpsyg.2015.01120/full
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2722922/
* https://www.hindawi.com/journals/complexity/2019/2952304/
* http://www.alice.id.tue.nl/references/kahnemann-2003.pdf
* https://stackoverflow.com/questions/616292/is-it-possible-for-a-computer-to-learn-a-regular-expression-by-user-provided-e
* https://ruccs.rutgers.edu/images/personal-rochel-gelman/publications/Obrecht_Chapman_Gelman_2007_Intuitive_t_Tests_Lay_use_of_statistical_information.pdf
* https://ir.lib.uwo.ca/cgi/viewcontent.cgi?referer=&httpsredir=1&article=1230&context=etd
* https://en.wikipedia.org/wiki/Sortition
* https://www.nature.com/articles/ncomms15694:
* https://en.wikipedia.org/wiki/Logic_learning_machine
* https://en.wikipedia.org/wiki/Hierarchical_classifier
* https://en.wikipedia.org/wiki/Quasi-likelihood
* https://www.microsoft.com/en-us/research/wp-content/uploads/2017/02/unknown_unknowns_identify_algo.pdf
* https://www.quora.com/Are-artificial-intelligence-compiler-theory-and-Automata-related-together-If-so-then-how


## Research
* https://elitedatascience.com/machine-learning-algorithms
* https://www.riskiq.com/blog/external-threat-management/machine-learning-silver-bullet/
* https://medium.com/data-from-the-trenches/marketing-attribution-tutorial-part-2-7bb78dec502
* https://www.ibm.com/developerworks/community/blogs/jfp/entry/Feature_Engineering_For_Deep_Learning?lang=en
* https://www.ibm.com/developerworks/community/blogs/jfp/entry/Machine_Learning_As_Prescriptive_Analytics?lang=en
* https://arxiv.org/pdf/1907.06094.pdf
* https://www.nasdaq.com/articles/5-ways-companies-are-transforming-their-businesses-machine-learning-2019-03-13
* https://www.codeproject.com/Articles/4414/A-Proposed-Model-for-Simulating-Human-Artificial-I
* https://sports.stackexchange.com/questions/749/do-basketball-players-tend-to-improve-at-shooting-free-throws-over-the-course-of
* https://sports.stackexchange.com/questions/12074/how-to-collect-stats-in-nba
* https://sports.stackexchange.com/questions/20922/is-there-a-standard-advanced-stat-in-basketball-for-measuring-player-consist
* https://prosportsanalytics.com/2017/05/25/predicting-nba-salaries-part-1/
* http://horror.dreamdawn.com/?p=49113
* https://www.gamasutra.com/blogs/PaulTozour/20141216/232023/The_Game_Outcomes_Project_Part_1_The_Best_and_the_Rest.php
* https://ai.stackexchange.com/questions/5577/is-it-possible-to-write-an-adaptive-parser
* https://conf.slac.stanford.edu/xldb2019/sites/xldb2019.conf.slac.stanford.edu/files/Wed_10.55_Seyed_Umar_BigQueryML-XLDB2019.pdf
* https://towardsdatascience.com/deep-neural-network-implemented-in-pure-sql-over-bigquery-f3ed245814d3

## SQL Algorithms
* https://thenewstack.io/sql-fans-can-now-develop-ml-applications/
* https://www.snowflake.com/blog/synthetic-data-generation-at-scale-part-2/
* https://towardsdatascience.com/machine-learning-with-sql-ae46b1fe78a9?gi=bd255df749bd
* https://towardsdatascience.com/learning-sql-201-optimizing-queries-regardless-of-platform-918a3af9c8b1

### SQL Architecture
### Why a SQLite-centric architecture is difficult for an LLM
### Expanded using The Eight Fallacies of Distributed Computing

### 1. The network is reliable

LLMs assume:

- databases live behind TCP
- retries are cheap
- connections can be recreated
- failures are transient

SQLite reality:

- the "network" is the filesystem
- a single failed write can corrupt the DB
- WAL mode failures are catastrophic
- file locks don't retry cleanly

LLM-generated code often includes:

- retry loops
- async writes
- background workers

All of which can hammer the single writer and corrupt the file.

### 2. Latency is zero

LLMs assume:

- queries are remote
- latency is dominated by network hops
- batching is optional

SQLite reality:

- latency is dominated by disk I/O
- batching is mandatory
- each write is a filesystem sync

LLMs generate:

- many small writes
- chatty ORM patterns
- per-row updates

This destroys SQLite performance.

### 3. Bandwidth is infinite

LLMs assume:

- databases can handle large result sets
- ORMs can hydrate huge objects
- schemas can grow arbitrarily

SQLite reality:

- the DB file must remain small
- reads are memory-mapped
- large rows block the writer

LLMs generate:

- wide tables
- unbounded JSON blobs
- `SELECT *` everywhere

This bloats the DB file and slows everything.

### 4. The network is secure

LLMs assume:

- the DB is behind a firewall
- authentication is external
- TLS is handled by the driver

SQLite reality:

- the DB is a file
- security = filesystem permissions
- no built-in auth

LLMs generate:

- connection strings with passwords
- TLS config
- user-based auth logic

All of which are meaningless for SQLite.

### 5. Topology doesn't change

LLMs assume:

- the DB endpoint is stable
- replicas exist
- failover is possible

SQLite reality:

- the DB file moves
- the file may be replaced
- the file may be copied
- the file may be locked by another process

LLMs generate:

- connection pools
- health checks
- failover logic

None of which apply to a file-based DB.

### 6. There is one administrator

LLMs assume:

- migrations run in a controlled environment
- schema changes are coordinated
- only one actor modifies the DB

SQLite reality:

- multiple processes may touch the file
- migrations can run out of order
- the file may be replaced manually
- the file may be edited by tools

LLMs generate:

- multi-step migrations
- schema diffs
- `ALTER TABLE` chains

These break easily when the file changes unexpectedly.

### 7. Transport cost is zero

LLMs assume:

- moving data is cheap
- exporting/importing is trivial
- backups are incremental

SQLite reality:

- copying the DB file is expensive
- backups require locking
- WAL mode complicates snapshots

LLMs generate:

- frequent full-file copies
- naive backup scripts
- sync-on-write patterns

These cause writer stalls and corruption.

### 8. The network is homogeneous

LLMs assume:

- all environments behave similarly
- drivers behave consistently
- SQL dialects are interchangeable

SQLite reality:

- SQLite SQL is unique
- PRAGMA behavior varies by platform
- filesystem semantics differ
- locking differs across OSes

LLMs generate:

- PostgreSQL syntax
- MySQL `LIMIT/OFFSET` patterns
- unsupported PRAGMAs
- nonexistent data types

This leads to runtime errors and silent failures.

### Synthesis: Why this breaks LLM reasoning

LLMs implicitly assume a distributed, service-based mental model:

- many writers
- many readers
- networked access
- concurrency
- retries
- failover
- schema evolution
- background workers

SQLite is the inverse:

- one writer
- many readers
- file-based access
- serialized writes
- no retries
- no failover
- strict schema
- no background workers

This is why LLMs generate code that:

- deadlocks
- corrupts the DB
- breaks migrations
- spams writes
- misuses concurrency
- assumes nonexistent features

## Data Quality
* http://www.oecd.org/statistics/statisticalresources.htm
* https://apiumhub.com/tech-blog-barcelona/introduction-perceptual-hashes-measuring-similarity/
* https://www.openprisetech.com/blog/i-predict-your-predictive-scoring-project-will-fail-heres-why-and-how-to-do-it-right/
* http://trap.ncirl.ie/3437/1/marinalambert.pdf
* https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/data-mining-using-machine-learning-to-rediscover-customers-paper.pdf
* https://docs.oracle.com/cd/E14004_01/books/PDF/MKTG_User.pdf
* https://steelkiwi.com/blog/what-is-machine-learning/
* https://www.altexsoft.com/blog/datascience/preparing-your-dat
* https://sports.stackexchange.com/questions/20922/is-there-a-standard-advanced-stat-in-basketball-for-measuring-player-consist
* https://sports.stackexchange.com/questions/12074/how-to-collect-stats-in-nba

## Techniques
* https://rosettacode.org/wiki/Rock-paper-scissors
* https://stripe.com/blog/fraud-reporting
* https://www.darpa.mil/news/2024/memory-safety-vulnerabilities
* https://twit.tv/posts/tech/can-open-source-dependencies-be-trusted-inside-litellm-malware-scare
* https://www.analyticsvidhya.com/glossary-of-common-statistics-and-machine-learning-terms/
* https://www.linkedin.com/pulse/predicting-buying-behavior-through-machine-learning-case-mitra/
* https://www.altexsoft.com/blog/datascience/preparing-your-dataset-for-machine-learning-8-basic-techniques-that-make-your-data-better/
* https://www.linkedin.com/pulse/naive-bayes-classifier-foundation-machine-learning-chase-perkins
* https://www.reddit.com/r/askscience/comments/3zghfk/mathematics_probability_question_do_we_treat_coin/
* https://statweb.stanford.edu/~susan/papers/headswithJ.pdf
* https://www.kaggle.com/yusukesaito0141/bigqueryml-is-all-you-need
* https://codegolf.stackexchange.com/questions/11880/build-a-working-game-of-tetris-in-conways-game-of-life
* https://gamedev.stackexchange.com/questions/55151/rpg-logarithmic-leveling-formula
* https://www.forbes.com/sites/audreymurrell/2019/05/30/big-data-and-the-problem-of-bias-in-higher-education/
* https://2021.ai/fairness-in-machine-learning/
* https://newsroom.haas.berkeley.edu/minority-homebuyers-face-widespread-statistical-lending-discrimination-study-finds/
* http://machineintelligenceafrica.org/about/
* https://www.technologyreview.com/s/613848/ai-africa-machine-learning-ibm-google/
* https://medium.com/pandorabots-blog/aiml-tutorial-the-srai-tag-5bb1f9d08169

## OCR
* https://www.makeuseof.com/tag/convert-handwriting-text-ocr/

## Decision Trees
* https://www.w3schools.com/python/python_ml_decision_tree.asp
* https://www.slideshare.net/ShivangiGupta54/tree-pruning-56173803
* https://machinelearningmastery.com/implement-decision-tree-algorithm-scratch-python/
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4980076/
* https://medium.com/greyatom/decision-trees-a-simple-way-to-visualize-a-decision-dc506a403aeb
* https://www.nltk.org/book/ch06.html
* https://sefiks.com/2018/10/27/how-pruning-works-in-decision-trees/

## Relational Data Interoperability
* http://www.kde.cs.tsukuba.ac.jp/~masa/papers/thesis.pdf
* http://cmj4.web.rice.edu/mat_vec.pdf
* https://core.ac.uk/download/pdf/34329967.pdf
* https://towardsdatascience.com/set-theory-basic-notation-da93c3d48090


## Full Text Faceted Search Engine Marketing
* https://lucene.apache.org/solr/guide/7_5/machine-learning.html
* https://findwise.com/blog/improve-search-relevance-using-machine-learning-statistics-apache-solr-learning-rank/
* https://www.hillstonenet.com/blog/a-hybrid-approach-to-detect-malicious-web-crawlers/
* http://www.cs.stir.ac.uk/~kms/schools/rps/index.php
* https://www.aclweb.org/anthology/D07-1086
* https://searchengineland.com/google-extends-same-meaning-close-variants-to-phrase-match-broad-match-modifiers-320138
* https://www.datacamp.com/community/tutorials/sem-data-science
* https://moz.com/blog/google-vs-bing-correlation-analysis-of-ranking-elements
* https://itnext.io/apache-solr-because-your-database-is-not-a-search-engine-57705352df8a
* https://content.iospress.com/articles/data-science/ds007
* https://spidermonkey.ca/robot.shtml
* https://docs.oracle.com/cd/E05317_01/psft/acrobat/dm0682.pdf

## NLP
* https://luckytoilet.wordpress.com/2018/01/01/real-world-applications-of-automaton-theory/
* https://en.wikipedia.org/wiki/Bag-of-words_model
* https://www.npmjs.com/package/search-index
* https://davidwalsh.name/open-search
* http://2ality.com/2013/06/chrome-omnibox-search.html
* https://docs.servicenow.com/bundle/london-platform-administration/page/integrate/inbound-other-web-services/task/t_BuildSearchProviderForInstance.html
* https://towardsdatascience.com/predicting-logics-lyrics-with-machine-learning-9e42aff63730
* https://www.newscientist.com/article/2115684-machine-learning-lets-computer-create-melodies-to-fit-any-lyrics/
* https://medium.com/@yashka.troy/alphabet-array-solving-anagrams-fc5e1ac68431
* https://www.scirp.org/journal/PaperInformation.aspx?PaperID=20943
* https://scholarsarchive.byu.edu/cgi/viewcontent.cgi?referer=&httpsredir=1&article=3813&context=etd
* http://www.lwebzem.com/cgi-bin/courses/course_view.cgi?c=naive_bayes_classification_course.cgi

## Music
* [Creating an AI Musician](https://www.youtube.com/watch?v=sS9wNOrw5EU)
* [Predicting Musical Genres](https://tmthyjames.github.io/2018/february/Predicting-Musical-Genres/)

## Modeling in Regex terminology

| **PCRE Feature**                     | **PCRE Support** | **LLM Simulation Capability** | **Notes**                                                                 |
|-------------------------------------|------------------|-------------------------------|--------------------------------------------------------------------------|
| Basic pattern generation            | ✅               | ✅                             | LLMs can generate and explain regex syntax from natural language prompts |
| Execution & matching                | ✅               | ❌                             | LLMs cannot run or evaluate regex patterns dynamically                   |
| Backtracking logic                  | ✅               | ❌                             | Runtime-dependent; LLMs are stateless and cannot simulate execution flow |
| Lookbehind (variable length)        | ✅               | ❌                             | Requires runtime context scanning; LLMs can describe but not execute     |
| Conditional subpatterns             | ✅               | ❌                             | LLMs cannot simulate conditional branching during pattern evaluation     |
| Recursive patterns (`(?R)`, `(?1)`) | ✅               | ❌                             | Requires stack-based evaluation; LLMs lack recursion simulation          |
| Atomic groups / possessive quant.   | ✅               | ❌                             | LLMs cannot simulate backtracking control or performance implications    |
| Unicode property matching (`\p{L}`) | ✅               | Partial                        | LLMs may describe or approximate but lack full Unicode property tables   |


## Patterns vs Modeling in OOP terminology
OOP metaphors for regex vs machine learning:

- **Regex as a static class**: defined once, tightly scoped, and does exactly what it says with no surprises.  
- **Regex as a factory pattern**: it instantiates only those objects (strings) that precisely match its blueprint.  
- **Regex as an interface contract**: every string must implement the expected “methods” (e.g., format) to be accepted.  
- **Regex as a sealed class**: behavior is closed for modification; the structure is rigidly defined.  
- **Regex generation as compile-time metaprogramming**: optimized, constrained, zero guesswork.

- **ML as an abstract base class**: it learns how to implement methods by example, leaving behaviors open-ended.  
- **ML as a dynamic dispatch system**: chooses its output based on learned runtime context.  
- **ML as a strategy pattern**: selects among learned approaches depending on the situation.  
- **ML as a polymorphic generator**: a single method (`generate_text`) might yield wildly different results depending on training.  
- **ML as reflection**: introspecting data and adapting to it—even if no prior blueprint exists.

## NLG
* title:machine title:learning title:lyrics -ext:pdf
* https://github.com/llSourcell/Rap_Lyric_Generator/blob/master/MarkovRap.py
* https://www.cjr.org/tow_center_reports/guide_to_automated_journalism.php/
* https://www.salesforce.com/blog/2016/09/artificial-intelligence-helps-small-businesses.html
* https://pdfs.semanticscholar.org/08ed/cd794d534450f46ba5969f3e4098a0b4c744.pdf
* https://www.import.io/post/neural-nets-how-regular-expressions-brought-about-deep-learning/
* http://www.agence-nationale-recherche.fr/Project-ANR-14-CE24-0033

## Gender Prediction
* https://pypi.org/project/gender-guesser/
* https://github.com/appeler/ethnicolr
* https://www.namsor.com/
* https://stephenholiday.com/articles/2011/gender-prediction-with-python/
* https://www.kdnuggets.com/2015/11/machine-learning-predict-gender.html
* https://github.com/alecglassford/compciv-2016/blob/master/projects/gender-detector-data/README.md

## Codegen
* https://www.functionize.com/blog/robot-framework-a-closer-look-at-keyword-driven-testing-approach/
* https://www.codeproject.com/Articles/1156694/A-Look-into-the-Future-Source-Code-Generation-by-t
* https://www.red3d.com/cwr/steer/

## Datasets
* https://en.wikipedia.org/wiki/List_of_datasets_for_machine-learning_research
* https://archive.ics.uci.edu/ml/datasets/letter+recognition
* https://medium.com/@saframpton/our-lossy-alphabet-a59516e8c3fb
* https://github.com/angular/code.angularjs.org/blob/master/1.4.9/docs/js/search-data.json

## Packages
* https://www.predictiveanalyticstoday.com/top-artificial-neural-network-software/
* https://www.kaggle.com/vimota/getting-started-with-bigquery-ml-in-r

## Classifiers
* https://blog.feedly.com/data-science-behind-recommendations-in-feedly/
* https://pdfs.semanticscholar.org/ccba/c9c9cda72b27bfda0d780be86da744b6ce7c.pdf
* https://www.supermarketguru.com/articles/the-first-of-its-kind-study-shows-ai-tool-can-improve-best-practices-in-managing-nut-allergies/
* https://www.businessinsider.com/how-to-say-hello-around-the-world-2015-8
* https://growth.wingify.com/what-you-need-to-know-before-you-board-the-machine-learning-train-a81c513098fe
* https://blog.fastforwardlabs.com/2017/03/09/fairml-auditing-black-box-predictive-models.html
* http://inverseprobability.com/talks/notes/the-three-ds-of-machine-learning.html
* https://www.scienceabc.com/innovation/how-did-the-nintendo-game-duck-hunt-work.html
* https://venturebeat.com/2019/01/18/machine-learning-is-rescuing-old-game-textures-in-zelda-and-final-fantasy/
* https://www.quora.com/Which-machine-learning-algorithms-do-Super-Smash-Bros-Wii-U-Amiibos-utilize
* https://towardsdatascience.com/how-to-win-over-70-matches-in-rock-paper-scissors-3e17e67e0dab

## Overkill / Over Engineering
```
options:
  - name: "GenAI"
    suited_for: "Large-scale creative generation tasks"
    cpu_cost: "High"
    gpu_cost: "High"
    cloud_IDE_time: "High"
    money_efficiency: "Low"
    comment: "Overkill for a CSV dataset of 500 rows."

  - name: "Discriminative AI"
    suited_for: "Large-scale classification or predictive tasks"
    cpu_cost: "Medium to High"
    gpu_cost: "High"
    cloud_IDE_time: "High"
    money_efficiency: "Low"
    comment: "Not cost-effective for only 500 rows."

  - name: "Machine Learning"
    suited_for: "Statistical modeling and predictions on moderate to large datasets"
    cpu_cost: "Moderate to High"
    gpu_cost: "Potentially high if complex models are used"
    cloud_IDE_time: "High (due to setup and iterative tuning)"
    money_efficiency: "Low to Moderate"
    comment: "The added overhead does not justify its use for such a small dataset."

  - name: "MechanicalTurk"
    suited_for: "Human-powered tasks (e.g., annotation) rather than computation"
    cpu_cost: "N/A"
    gpu_cost: "N/A"
    cloud_IDE_time: "Not applicable"
    money_efficiency: "Low (costs for human labor are high)"
    comment: "Not applicable for computational analysis of the dataset."

  - name: "Pandas"
    suited_for: "Data manipulation and analysis on small to moderate datasets"
    cpu_cost: "Very low"
    gpu_cost: "None required"
    cloud_IDE_time: "Minimal (runs locally on a standard CPU)"
    money_efficiency: "High (free and open source)"
    comment: "Ideal choice for a 500-row CSV dataset."

  - name: "Spreadsheet Macro"
    suited_for: "Simple data tasks in tools like Excel or Google Sheets"
    cpu_cost: "Very low"
    gpu_cost: "Not applicable"
    cloud_IDE_time: "Minimal (often built into desktop or web apps)"
    money_efficiency: "High (if software/subscriptions are already in use)"
    comment: "Works well for basic tasks but lacks the flexibility of Pandas for more in-depth analysis."
```

## Deepfake Detection
* https://regtechafrica.com/thaless-friendly-hackers-unit-invents-metamodel-to-detect-ai-generated-deepfake-images/
* https://www.ycombinator.com/companies/reality-defender

## Fantasy Basketball
* https://basketball.fantasysports.yahoo.com/nba/167497/
* https://developer.yahoo.com/fantasysports/guide/

## Fantasy Football
* https://archive.fantasysports.yahoo.com/nfl/2016/560404/
* https://www.nfl.com/playerhealthandsafety/resources/press-releases/top-finishers-in-nfl-data-challenge-improve-league-s-ability-to-predict-injuries

## Dictionaries
* https://www.tutorialspoint.com/adobe_robohelp/adobe_robohelp_creating_indexes_keywords.htm

## Vendors
* https://dodsoco.ogc.osd.mil/Portals/102/Documents/Conflicts/2025%2025K%20(FY2024).pdf
* https://www.academia.edu/7921844/THE_QUEST_FOR_ARTIFICIAL_INTELLIGENCE
* https://www.mdpi.com/2079-9292/15/9/1833

## Chatbots
* https://chatbotslife.com/text-classification-using-algorithms-e4d50dcba45
* https://www.codeproject.com/Articles/12454/Developing-AI-chatbots
* https://www.tutorialspoint.com/aiml/
* https://blog.publicinput.com/news/blog/introducing-kevin-kamto-and-machine-learning-92c8cd0d67cf
* https://chatbotsmagazine.com/what-is-the-working-of-a-chatbot-e99e6996f51c
* https://www.marutitech.com/why-can-chatbots-replace-mobile-apps-immediately/
* https://www.gamasutra.com/view/feature/132155/beyond_aiml_chatbots_102.php
* https://easydita.com/a-chatbot-maturity-model/
* https://www.sam-solutions.com/blog/java-is-it-the-best-language-for-artificial-intelligence/
* https://chatterbot.readthedocs.io/en/stable/tutorial.html

## Slackbots
* https://medium.com/slack-developer-blog/conversing-with-ai-on-slack-5af2561f98a5
* https://medium.com/@SAPCAI/a-natural-language-slackbot-19ca5b0fc64b
* https://uxplanet.org/design-lessons-from-building-an-ai-slackbot-for-uncle-brian-73f5a9b1fe89
* https://dzone.com/articles/build-a-scheduler-slackbot-in-30-minutes

## Finite State Machine
* https://borjaballe.github.io/other/phdthesis.pdf
* https://dzone.com/articles/neural-networks-and-automata-theory
* https://www.quora.com/Arent-Neural-Networks-just-State-Machines
* https://www.bennadel.com/blog/2241-parsing-csv-data-with-an-input-stream-and-a-finite-state-machine.htm
* https://papers.nips.cc/paper/757-fools-gold-extracting-finite-state-machines-from-recurrent-network-dynamics.pdf

## Relational Data
* https://machinelearningmastery.com/large-data-files-machine-learning/
* https://towardsdatascience.com/why-does-ai-ml-considering-the-examples-of-chatbots-creation-20b1906274f8

## Semantic Data
* https://www.kdnuggets.com/2015/05/webdatacommons-data-web-scale-mining.html
* https://lemire.me/blog/2014/12/02/when-bad-ideas-will-not-die-from-classical-ai-to-linked-data/
* https://www.anomalo.com/blog/data-quality-in-machine-learning-best-practices-and-techniques/
* https://spotintelligence.com/2023/04/07/data-quality-machine-learning/
* https://www.oracle.com/database/what-is-data-management/

## Recognition
* https://www.asug.com/news/costco-bakes-machine-learning-into-a-tasty-customer-experience
* https://gdpr.report/news/2017/08/23/deep-learning-not-ai-future/
* https://www.codeproject.com/Articles/1273113/Apple-tron-an-AI-for-farmers
* https://rationalwiki.org/wiki/Machine_learning
* https://www.oreilly.com/library/view/natural-language-annotation/9781449332693/ch04.html
* https://www.quora.com/How-do-I-design-a-system-to-query-the-database-based-on-natural-language-input

## Video Games
### Perspectives
```
+----------------------------------------------------------------------------------+
|                           GAME DESIGNERS ON AI                                   |
+----------------------------------------------------------------------------------+
|                                                                                  |
|   John Carmack (Interview: IGN, 2023)                                            |
|   https://en.wikipedia.org/wiki/John_Carmack                                     |
|   --------------------------------------------------------------------------------|
|   "AI should empower developers, not replace them."                               |
|   - From an IGN interview discussing generative AI in game production             |
|                                                                                  |
|                                                                                  |
|   John Romero (Interview: PC Gamer, 2023)                                        |
|   https://en.wikipedia.org/wiki/John_Romero                                      |
|   --------------------------------------------------------------------------------|
|   "Game design is a human craft. AI can't replace the designer."                  |
|   - From a PC Gamer interview on AI and creative authorship                       |
|                                                                                  |
|                                                                                  |
|   Warren Spector (Interview: VentureBeat, 2022)                                  |
|   https://en.wikipedia.org/wiki/Warren_Spector                                   |
|   --------------------------------------------------------------------------------|
|   "AI-generated content lacks intention and meaning."                              |
|   - From a VentureBeat interview on generative AI in narrative design             |
|                                                                                  |
+----------------------------------------------------------------------------------+
```

* https://aidungeon.com/
* https://www.gamasutra.com/view/news/269634/7_examples_of_game_AI_that_every_developer_should_study.php
* https://bleacherreport.com/articles/2796233-inside-nba2ks-journey-to-the-top-of-sports-gaming
* https://www.gamasutra.com/view/news/296245/Have_a_peek_inside_the_AI_code_of_Street_Fighter_II.php
* https://www.gamasutra.com/view/news/316060/Blizzard_experiments_with_machine_learning_to_fight_Overwatch_toxicity.php
* https://www.gamasutra.com/view/news/336455/Learn_how_machine_learning_can_help_you_make_better_games_at_GDC_2019.php
* https://www.gamasutra.com/blogs/BenWeber/20190426/340293/PortfolioScale_Machine_Learning_atZynga.php
* https://towardsdatascience.com/an-exploration-of-neural-networks-playing-video-games-3910dcee8e4a
* https://deepmind.com/blog/article/alphastar-mastering-real-time-strategy-game-starcraft-ii
* https://www.freecodecamp.org/news/how-to-use-ai-to-play-sonic-the-hedgehog-its-neat-9d862a2aef98/

## Prediction
* https://www.raymondcamden.com/2025/08/13/adding-programming-language-detection-with-built-in-chrome-ai
* https://www.hackerfactor.com/GenderGuesser.php#Analyze
* https://dalibornasevic.com/posts/61-intro-to-machine-learning-in-ruby
* http://blogs.perl.org/users/sergey_kolychev/2017/02/machine-learning-in-perl.html
* https://www.andrewthompson.co/2012/12/prototyping-with-googles-prediction-api.html
* https://php-ml.readthedocs.io/en/latest/machine-learning/datasets/csv-dataset/
* https://code.msdn.microsoft.com/windowsdesktop/Getting-Started-with-34722da0#content
* http://pdl.perl.org/?docs=FAQ
* https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3111592/
* https://automatedinsights.com/customer-stories/associated-press/
* https://www.slideshare.net/judederick/whitepaper-1-butterfly-effect-and-big-data
* https://gigazine.net/gsc_news/en/20180420-machine-learning-predict-chaos/
* http://www.stsci.edu/~lbradley/seminar/butterfly.html
* https://www.quantamagazine.org/machine-learnings-amazing-ability-to-predict-chaos-20180418/
* https://en.wikipedia.org/wiki/Trivia
* https://en.wikipedia.org/wiki/Shahnameh

## Biased Data
* https://www.inc.com/kit-eaton/why-it-matters-that-googles-ai-gemini-chatbot-made-death-threats-to-a-grad-student/91019626
* https://www.scienceabc.com/innovation/what-is-moravecs-paradox-definition.html
* https://swangroup.net/podcast/diverse-ai-with-rajvir-madan/

## Deepfakes
* https://apps.dtic.mil/sti/citations/trecms/AD1180860
* https://apps.dtic.mil/sti/trecms/pdf/AD1180860.pdf
* https://apps.dtic.mil/sti/trecms/pdf/AD1178469.pdf
* https://www.darpa.mil/news-events/2024-03-14
* https://www.youtube.com/watch?v=10ENWUrzj-o
* https://www.darpa.mil/news-events/2023-06-16

## Architecture
```
pipeline:
  name: hybrid_ingestion_ml_convergence
  description: >
    Multi-source ingestion pipeline combining pull, push, and scrape-based data,
    converging via machine learning into a synthesized table using PostgresML,
    pgvector, and Hugging Face embeddings.

  components:
    - name: Pull API
      type: source
      cadence: runtime polling
      output_table: table_a_pull
      notes: >
        Fetches structured data at runtime. Stored in Table A with shared_id.

    - name: Push API
      type: source
      cadence: near-real-time
      output_table: table_b_push
      notes: >
        Event-driven ingestion. Stored in Table B with shared_id.

    - name: Headless Browser Scraper
      type: source
      cadence: cron-scheduled
      dependencies: [table_a_pull, table_b_push]
      output_table: table_c_scrape
      notes: >
        Uses metadata from A and B as URL parameters. Scraped data stored in Table C.

    - name: Hugging Face Embedding
      type: transformation
      model: sentence-transformers/all-MiniLM-L12-v2
      output: pgvector column
      notes: >
        Converts text fields from A, B, C into vector embeddings for semantic synthesis.

    - name: pgvector
      type: storage_extension
      role: embedding storage
      vector_size: 768
      indexing: HNSW or IVFFlat
      notes: >
        Stores high-dimensional embeddings for similarity search and clustering.

    - name: PostgresML
      type: in-database_ml
      libraries: [scikit-learn, xgboost, pytorch]
      input_tables: [table_a_pull, table_b_push, table_c_scrape, pgvector]
      output_table: table_d_ml_convergence
      notes: >
        Trains and infers models directly inside PostgreSQL. Outputs predictions or features.

  tables:
    - name: table_a_pull
      schema: [shared_id, payload_a...]
    - name: table_b_push
      schema: [shared_id, payload_b...]
    - name: table_c_scrape
      schema: [shared_id, payload_c...]
    - name: table_d_ml_convergence
      schema: [shared_id, features_xyz]
      lineage: derived from A, B, C, and embeddings

  auditability:
    shared_identifier: shared_id
    primary_key_usage: none
    join_strategy: deferred correlation
    feature_lineage: >
      All features in Table D are traceable to original ingestion sources and embedding vectors.
    model_versioning: enabled
    training_metadata: stored in postgresml schema

  diagram: |
    # Hybrid Ingestion + ML Convergence Pipeline
    #
    # ┌────────────┐
    # │ Pull API   │──┐
    # │ (runtime)  │  │
    # └────────────┘  │
    #                 ▼
    # ┌────────────────────────────┐
    # │ Table A: Pull Data         │
    # └────────────┬───────────────┘
    #              │
    # ┌────────────▼───────────────┐
    # │ Push API                   │
    # │ (near-real-time)          │
    # └────────────┘              │
    #                             ▼
    # ┌────────────────────────────┐
    # │ Table B: Push Data         │
    # └────────────┬───────────────┘
    #              │
    # ┌────────────▼───────────────┐
    # │ Headless Browser Scraper   │
    # │ (cron + metadata from A,B) │
    # └────────────┘              │
    #                             ▼
    # ┌────────────────────────────┐
    # │ Table C: Scraped Data      │
    # └────────────┬───────────────┘
    #              │
    #              ▼
    # ┌────────────────────────────┐
    # │ Hugging Face Embeddings    │
    # └────────────┬───────────────┘
    #              ▼
    # ┌────────────────────────────┐
    # │ pgvector Storage           │
    # └────────────┬───────────────┘
    #              ▼
    # ┌────────────────────────────┐
    # │ PostgresML Inference       │
    # └────────────┬───────────────┘
    #              ▼
    # ┌────────────────────────────┐
    # │ Table D: ML Convergence    │
    # └────────────────────────────┘
```

## Missing Data
| Invention              | Inventor          | Location      | Family                     | Heirs                           | Legacy                                                                                  | Reason for Unknowns                                                                       |
|------------------------|-------------------|---------------|----------------------------|--------------------------------|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Wheel-lock Musket      | Unknown           | Europe        | Not specifically documented| Not specifically documented    | The invention paved the way for future advancements in firearm design, influencing the development of more sophisticated ignition mechanisms such as the flintlock. | The specific inventor is not documented due to the collaborative and evolving nature of firearm technology during this period. |
| Horizontal Water Wheel | Unknown           | Europe        | Not specifically documented| Not specifically documented    | Its broader application and inventor of this specific design are not clearly documented. | The broader application and specific inventor are not documented, as many designs were often conceptualized and adapted by various individuals over time. |

## Vector Features in RDBMSs
| Database   | Feature                      | Description                                                                                                  | URL                                                                                                 | Version Introduced |
|------------|------------------------------|--------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|---------------------|
| PostgreSQL | pgvector                     | An open-source extension that adds support for vector operations and similarity searches.                   | [pgvector](https://github.com/pgvector/pgvector)                                                    | 12.4                |
| MySQL      | MySQL HeatWave               | Includes support for vector store and generative AI capabilities, performing similarity searches with LLMs. | [HeatWave](https://dev.mysql.com/doc/heatwave/en/)                                                  | 8.0                 |
| MariaDB    | MariaDB Vector               | Allows storing and searching vector data using a modified HNSW algorithm for fast similarity searches.       | [Vector](https://www.datacamp.com/tutorial/pgvector-tutorial)                                       | 11.7                |
| Sybase     | Sybase Features              | Currently does not have built-in vector database features similar to PostgreSQL, MySQL, and MariaDB.        | [Sybase Features](https://www.teradata.com/insights/ai-and-machine-learning/in-database-feature-engineering) | N/A                 |
| Teradata   | Teradata Features            | Teradata provides advanced vector capabilities for data analysis and machine learning applications.         | [Teradata Features](https://www.datacamp.com/blog/the-top-5-vector-databases)                       | 16.20               |


## Bad Fit
### What types of data is most poorly labeled among publicly traded companies?

Publicly traded companies often struggle with labeling certain types of data accurately. Some of the most poorly labeled data include:

1. **Soft Information**: This includes intangible assets like the value of research and development, employee training, and morale. These are difficult to quantify and often lead to inconsistencies in reporting.
2. **Financial Data**: Despite efforts to standardize financial reporting with formats like XBRL (Extensible Business Reporting Language), there are still issues with comparability and accuracy.
3. **Non-Financial Metrics**: Data related to environmental, social, and governance (ESG) factors can be inconsistently labeled and reported, leading to difficulties in comparison and analysis.

Would you like to know more about how companies can improve their data labeling practices?

## Bad Data
```
create_llm_with_bad_quality_data:
  steps_and_pitfalls:
    data_collection:
      poor_data_sources: "Using unreliable or unverified sources can result in collecting irrelevant or incorrect information."
      lack_of_diversity: "If the data lacks diversity in language, style, and context, the model will struggle to generalize and understand different inputs."
    data_preprocessing:
      minimal_cleaning: "Not cleaning or preprocessing data properly leads to noisy inputs, including spelling mistakes, grammatical errors, and inconsistent formatting."
      biased_data: "Training with biased data can reinforce harmful stereotypes and provide skewed responses."
    model_training:
      overfitting: "Training with poor quality data can cause overfitting, where the model performs well on the training data but poorly on new, unseen data."
      low_accuracy: "The model will have low accuracy and poor generalization capabilities due to the flawed input data."
    evaluation_and_tuning:
      inaccurate_evaluation: "Evaluating the model with low-quality validation data results in misleading performance metrics."
      poor_tuning: "Inadequate hyperparameter tuning can further degrade the model's performance."
  consequences:
    unreliable_outputs: "The model will generate inaccurate and unreliable responses, undermining its usefulness."
    reinforcement_of_biases: "Using biased data can perpetuate and amplify existing biases."
    increased_risks: "Deploying such a model can lead to misinformation and ethical concerns."
```

### Hardware/Software Interop Limitations
| Dimension | Automated Car Wash | Automated Code Generation | COBOL | Elixir | Embedded C++ | Embedded C | BrightScript / SceneGraph | VHDL | Verilog |
|----------|--------------------|---------------------------|-------|--------|---------------|-------------|----------------------------|-------|---------|
| Core Task | Physical cleaning | Code synthesis | Legacy business logic; automation scaffolds copybooks | Concurrency pipelines; automation must respect OTP | Firmware-level C++ targeting microcontrollers | Firmware-level C targeting microcontrollers | UI/layout scripting; automation generates SceneGraph nodes | Hardware description; automation generates synthesizable VHDL | Hardware description; automation generates synthesizable Verilog |
| Intrinsic Limitation | No human judgment | No deep intent understanding | Hard to infer business rules | Hard to infer supervision trees | Hard to infer memory, timing, and hardware constraints | Hard to infer register-level and ISR constraints | Hard to infer Roku UI lifecycle | Hard to infer timing, clocking, and synthesis constraints | Hard to infer signal semantics, blocking vs nonblocking behavior |
| Adaptability | Low | Medium | Rigid syntax | High concurrency flexibility | Constrained by MCU architecture | Constrained by MCU architecture | Platform-limited | Strict hardware semantics; limited flexibility | Strict hardware semantics; limited flexibility |
| Granularity of Control | Coarse | Medium | Boilerplate only | Processes but not supervision strategy | Classes/templates but not hardware architecture | Functions/ISRs but not hardware architecture | UI nodes but not UX nuance | Entities/architectures but not timing closure | Modules/always-blocks but not timing closure |
| Error Detection | None | Weak | Structural errors only | Concurrency/runtime issues | Compiler catches syntax; runtime catches hardware faults | Compiler catches syntax; runtime catches hardware faults | Runtime-heavy | Compiler catches syntax; synthesis catches hardware violations | Compiler catches syntax; synthesis catches hardware violations |
| Handling Edge Cases | Poor | Mixed | Undocumented legacy quirks | Distributed edge cases | Interrupt timing, memory limits, undefined behavior | Register timing, memory limits, undefined behavior | Firmware quirks | Clock domain crossings, metastability, resource limits | Race conditions, blocking/nonblocking hazards |
| Customization | Limited | High-ish | CRUD scaffolding | Pipeline scaffolding | Firmware scaffolding | Firmware scaffolding | UI skeletons | HDL scaffolding only | HDL scaffolding only |
| Risk Profile | Physical damage | Logical damage | Misrepresented financial logic | Incorrect concurrency semantics | Hardware faults, undefined behavior | Hardware faults, undefined behavior | UI runtime errors | Hardware misbehavior, timing failures | Hardware misbehavior, race conditions |
| Feedback Loop | None | Weak | Structural feedback only | Runtime feedback | Compiler + runtime debugging | Compiler + runtime debugging | Runtime feedback | Simulation feedback; synthesis feedback | Simulation feedback; synthesis feedback |
| Quality Ceiling | Good enough | Good enough | Scaffolding only | Boilerplate only | Synthesizable firmware but not optimized | Synthesizable firmware but not optimized | UI skeletons only | Synthesizable but not optimized | Synthesizable but not optimized |
| Quality Variability | Low | High | Stable but simplistic | Varies with concurrency hints | Varies with hardware constraints | Varies with hardware constraints | Stable but limited | Stable syntax; variable synthesis results | Stable syntax; variable synthesis results |
| Dependency on Input | Car shape | Prompt clarity | Explicit business rules | Explicit process boundaries | Explicit MCU specs, timing, memory | Explicit MCU specs, timing, memory | Explicit UI hierarchy | Explicit timing, clocking, and resource constraints | Explicit signal behavior and timing constraints |
| Human Intervention Needed | Yes | Yes | Business logic | OTP design | Hardware architecture, timing, memory layout | Hardware architecture, timing, memory layout | UX | Timing closure, resource planning | Timing closure, race avoidance |
| Repeatability | High | Medium | Deterministic | Varies | Deterministic code; hardware behavior may vary | Deterministic code; hardware behavior may vary | Deterministic | Deterministic HDL; synthesis may vary | Deterministic HDL; synthesis may vary |
| What It Replaces | Manual washing | Manual coding | Copybook boilerplate | Pipeline scaffolding | Firmware boilerplate | Firmware boilerplate | UI node scaffolding | HDL boilerplate | HDL boilerplate |
| What It Cannot Replace | Skilled detailing | Skilled engineering | Domain-heavy COBOL logic | OTP architecture | Hardware-aware firmware engineering | Hardware-aware firmware engineering | UX design | Hardware architecture, timing engineering | Hardware architecture, timing engineering |

### Language Ambiguity Limitations
| Language     | Ambiguity Source                         | LLM Challenge                              | Runtime Semantics                          | GitHub Topic URL                                      |
|--------------|------------------------------------------|--------------------------------------------|--------------------------------------------|--------------------------------------------------------|
| Emacs Lisp   | Dynamic scoping, buffer-local variables, interactive REPL | Misinterprets scope and buffer context     | Dynamically scoped; evaluated in live editor buffers | [Emacs Lisp GitHub Topic](https://github.com/topics/emacs-lisp) |
| DSSSL        | Functional style with pattern matching, SGML tree traversal | Misunderstands document tree navigation and flow control | Tree-based transformation; declarative semantics | [DSSSL Stylesheets for DocBook](https://github.com/docbook/dsssl) |
| Tcl          | String-based syntax, quoting, `eval`     | Misparses commands and substitution logic  | Everything is a string; dynamic command parsing | [Tcl GitHub Topic](https://github.com/topics/tcl)      |

### Proprietary Limitations
| Blog type                          | LLM data sparsity | LLM limitations | LLM vs proprietary data |
|------------------------------------|-------------------|-----------------|-------------------------|
| Developer & coding blogs           | Moderate          | Struggles with up-to-date frameworks, versioning, and producing production-ready code without errors | Proprietary repos (GitHub, StackOverflow) provide fresher, structured examples than general LLM training |
| Finance & investing blogs          | High              | Limited access to real-time market data; risk of outdated compliance/regulatory info | Proprietary financial feeds (Bloomberg, Reuters) vastly outperform LLM general corpora for timeliness |
| Accessibility & internationalization blogs | High        | Sparse coverage of niche accessibility standards; difficulty applying region-specific regulations consistently | Proprietary compliance databases (WCAG audits, ISO standards) offer authoritative detail missing in LLM data |
| Policy & institutional analysis blogs | High            | Weakness in synthesizing nuanced legal/political frameworks; risk of oversimplification or bias | Proprietary think-tank archives and legal databases provide depth and accuracy beyond LLM general text |

### Binary Limitations
- LLM APIs simplify geolocation integration by:
  - Handling natural language queries directly.
  - Returning structured, context‑aware outputs.
  - Reducing developer overhead (no scraping/parsing needed).

- Limitations of LLM APIs:
  - Cannot natively process binary data (images, audio, video) without multimodal extensions.
  - Limited in direct geospatial computation (coordinate math, GIS projections).
  - May hallucinate or misinterpret ambiguous queries without authoritative grounding.
  - Do not provide real‑time indexed binary datasets.
  - Higher cost and latency compared to lightweight search queries.

- Traditional search engine capabilities with binary data:
  - Index and retrieve image files (JPEG, PNG) with metadata such as EXIF geotags.
  - Index and retrieve audio/video files with embedded metadata (MP3 ID3 tags, MP4 geolocation).
  - Provide reverse image search to locate visually similar content and infer location.
  - Extract binary metadata (timestamps, GPS coordinates) directly from indexed files.
  - Support file type filters (PDFs, images, videos) for geolocation clues.

### Extension API Limitations
| [Training Area](https://arxiv.org/abs/2305.18290) | [SSI Model (0–100)](https://arxiv.org/abs/2105.00806) | [Custom Apache httpd Directives Model (0–100)](https://arxiv.org/abs/1405.6762) |
|---------------------------------------------------|--------------------------------------------------------|----------------------------------------------------------------------------------|
| Domain Scope Complexity | 10 | 95 |
| Data Availability | 5 | 98 |
| Grammar / Syntax Complexity | 15 | 90 |
| Context / Nesting Depth | 10 | 97 |
| Directive Interaction Complexity | 20 | 95 |
| Safety Rule Modeling | 25 | 92 |
| Error Pattern Variety | 15 | 88 |
| Fine‑Tuning Difficulty | 20 | 97 |
| PR Review Reasoning Difficulty | 30 | 94 |
| Risk of Misinterpretation | 10 | 93 |

### Runtime Limitations
| Limitation                                            | Description                                                                                   | Reference URL                                               |
|--------------------------------------------------------|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| No Real-Time Packagist Access                          | LLMs don't fetch live metadata from Packagist, so suggestions may be outdated.               | https://packagist.org                                       |
| No Runtime Environment Execution                       | LLMs can't execute `composer install` or `composer update` in a real environment.            | https://getcomposer.org/doc/03-cli.md                       |
| Limited Insight into Private Repositories              | Custom, private, or forked repositories aren't visible to LLMs unless manually shared.        | https://getcomposer.org/doc/articles/handling-private-packages.md |
| No Extension Compatibility Testing                     | PHP extensions or OS-specific issues affecting dependencies can't be evaluated directly.     | https://getcomposer.org/doc/articles/troubleshooting.md     |
| Lack of Custom Script Awareness                        | Composer scripts (`scripts`, `pre-install-cmd`, etc.) may affect behavior in unseen ways.    | https://getcomposer.org/doc/articles/scripts.md             |
| No Package-Specific Internal Logic Understanding       | LLMs can't analyze package source code to detect deep conflicts or behaviors.                 | https://getcomposer.org/doc/04-schema.md                    |

### Machine Specific Limitations
```
+ Rank | Tech Stack Layer                  | Commoditization Level | Notes                                                | Most Popular Specification            | LLM Limitations                                      |
+------+-----------------------------------+-----------------------+------------------------------------------------------+---------------------------------------+------------------------------------------------------+
| 1    | Firmware (BIOS, device microcode) | Greatest              | Standardized across devices; vendor-supplied updates | UEFI (Unified Extensible Firmware Interface) | Cannot directly interact with low-level firmware; limited to documentation parsing. |
| 2    | Mainframe Operating Systems       | High                  | Specialized but standardized in enterprise contexts  | IBM z/OS                              | Limited training data; struggles with proprietary commands and closed vendor docs.   |
| 3    | Mainframe Databases               | High                  | Relational DBs tightly integrated with mainframe OS  | IBM Db2 for z/OS                      | Weak at proprietary SQL dialects; cannot execute queries, only generate examples.    |
| 4    | Networking & Load Balancing       | High                  | TCP/IP, HTTP, DNS, reverse proxies, CDNs             | TCP/IP + Nginx reverse proxy           | Cannot simulate live traffic; limited to static config generation and log parsing.   |
| 5    | Search Appliances                 | Moderate              | Enterprise search devices/software, commoditized but vendor-specific | ElasticSearch                         | Limited to text-based query generation; cannot index or crawl actual datasets.       |
| 6    | DevOps Tooling (CI/CD pipelines)  | Moderate              | Jenkins, GitHub Actions, GitLab CI                   | GitHub Actions                         | Cannot run pipelines; limited to generating YAML configs and workflow templates.     |
| 7    | Data Backup and Archival          | Moderate-Low          | Essential but commoditized; standardized across vendors | Veeam Backup & Replication            | Cannot perform backups; limited to policy description and scheduling suggestions.    |
| 8    | ETLs (Extract, Transform, Load)   | Moderate-Low          | Data pipelines semi-commoditized; still org-specific | Apache Airflow                         | Cannot execute ETL jobs; limited to generating DAGs or pseudocode for pipelines.     |
| 9    | Frameworks (web, mobile)          | Lower                 | Django, Rails, React; tied to ecosystems             | React (JavaScript)                     | Cannot render UI; limited to code snippets and architectural guidance.               |
| 10   | UX/UI Design & Product Strategy   | Least                 | Creative, context-specific, highly differentiated    | Figma design system                    | Cannot design visually; limited to textual wireframes or heuristic suggestions.      |
```

## Data Quality Limitations
* a comprehensive markdown source table with upcs and release dates, developer, publisher, and number of players
* Physical world games of chance have triggered absurd responses from machine learning algorithms, such as this:
```
import random
from collections import defaultdict

# Initialize move history
move_history = []

# Function to predict the next move
def predict_next_move(history):
    if len(history) < 2:
        return random.choice(['rock', 'paper', 'scissors'])
    
    # Analyze the last two moves
    last_move = history[-1]
    second_last_move = history[-2]
    
    # Predict based on pattern
    if second_last_move == 'rock' and last_move == 'paper':
        return 'scissors'
    elif second_last_move == 'paper' and last_move == 'scissors':
        return 'rock'
    elif second_last_move == 'scissors' and last_move == 'rock':
        return 'paper'
    
    return random.choice(['rock', 'paper', 'scissors'])

# Simulate a game
for _ in range(10):
    opponent_move = random.choice(['rock', 'paper', 'scissors'])
    move_history.append(opponent_move)
    predicted_move = predict_next_move(move_history)
    print(f"Opponent Move: {opponent_move}, Predicted Move: {predicted_move}")
```

## Purposeful Exacerbation of Logical Fallacies in Algorithms

When algorithms are purposefully designed to exacerbate logical fallacies like the Gambler's Fallacy and the Hot-Hand Fallacy, it is often to exploit certain behaviors or patterns for specific outcomes, typically in trading or investment contexts. Here are some ways it might happen:

### Market Manipulation
Algorithms can be designed to create artificial demand or supply in the market by repeatedly trading based on recent performance, making it appear as though certain stocks are trending. This can mislead other traders into believing there is a sustained trend, which isn't actually based on underlying fundamentals.

### Reinforcing Biases
By emphasizing recent trends and neglecting the inherent randomness, these algorithms can exploit the Hot-Hand Fallacy. This can drive up the prices of certain assets artificially, creating a bubble that savvy traders might plan to exploit by shorting once the market corrects itself.

### Echo Chamber Effect
Algorithms that amplify the Gambler's Fallacy might focus on past losses or downturns, driving prices down further than warranted by fundamentals. This can lead to undervaluation of assets, which can be exploited later when market corrections occur.

### Encouraging Risky Behavior
By giving undue weight to recent successes, such algorithms can encourage investors to make increasingly risky bets, believing their 'streak' will continue. This can lead to greater market volatility, which can be advantageous to certain trading strategies.

### High-Frequency Trading (HFT)
In HFT, algorithms may exploit micro-trends by making thousands of trades per second, based on minute price movements and past performance trends. This can distort market prices and create opportunities for profit by capitalizing on these artificial fluctuations.

It's worth noting that such practices are often scrutinized and regulated to prevent market abuse and protect investors.

## Data Cleaning

https://www.kaggle.com/code/loganlauton/basic-data-clean-helper-nba-players-team-data

## Case Studies on Garbage Data
```
studies:
  - title: "Quantifying Outlierness of Funds from their Categories using Supervised Similarity"
    description: "This study explores the impact of miscategorization in mutual funds using a machine learning approach. The researchers found a strong relationship between miscategorization and future returns, highlighting the significant implications for allocation decisions and investment fund managers."
    url: "https://arxiv.org/abs/2003.02924"

  - title: "Bias and Unfairness in Machine Learning Models: A Systematic Review"
    description: "This systematic review examines the current knowledge on bias and unfairness in machine learning models. It discusses various datasets, tools, fairness metrics, and methods for identifying and mitigating bias. The review emphasizes the importance of addressing miscategorization to ensure fair and unbiased models."
    url: "https://www.mdpi.com/2076-3417/10/18/6462"

  - title: "Evolution and Impact of Bias in Human and Machine Learning Algorithm Interaction"
    description: "This research investigates the iterative interaction between humans and machine learning algorithms. The study highlights how biased data and miscategorization can lead to algorithmic bias, which can further exacerbate the problem through iterative processes."
    url: "https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0226801"
```

## Human Friendly, Machine Unfriendly
```
Legacy MIME types that are completely unusable for machine learning are typically those that don't contain any meaningful data or are not structured in a way that machine learning algorithms can process. Examples include:

- **application/octet-stream**: This is a generic binary data format that doesn't provide any information about the content, making it unusable for machine learning without additional processing.
- **application/x-unknown**: This MIME type indicates that the content type is unknown, which means there's no specific format or structure to work with.
- **text/plain**: While plain text can be used for some machine learning tasks, it lacks the structure and richness of more complex data formats like JSON or XML, making it less useful for many applications.

In general, for machine learning, you want data in structured formats like JSON, XML, CSV, or specific file formats like images (JPEG, PNG) or audio (MP3, WAV) that can be easily parsed and processed by algorithms.
```

### Dependency of LLMs on Prior Art

LLM Assistance depends on these assumptions:

- Specifications  
  The model can only propose boilerplate because it has seen descriptions of how such boilerplate is organized.  
  Without this exposure, it would not even know the naming conventions or order of operations.

- Sample code  
  The model can suggest parsing logic, test scaffolding, or refactoring patterns because it has seen similar code during training.  
  Without this, it could not meaningfully comment on Pull Requests.

- Existing literature  
  The model can explain protocol concepts, enumerate edge cases, and identify inconsistencies because it has been exposed to general networking knowledge.  Without this, it would not be able to reason about syntax or semantics at all.

#### Bottom line

>Only trust technology to make you faster at the parts you already know how to verify.

## Unfriendly
* Use non-semantic formatting: code block everything, insert bookmarks randomly, use bold fonts instead of headings
* Prefer long, convoluted sentences with multiple clauses and unclear referents
* Use inconsistent terminology: switch terms mid-paragraph, invent acronyms without explanation
* Embed critical information in audio/video
* Rely on visual styling (colors, font sizes, text decoration) to convey meaning
* Avoid sectioning: write in one giant block of text
* Repeat phrases excessively to confuse token weighting
* Export only as PDF
* Replace headings with bookmarks
* Use tabs and spaces interchangeably
* Nest lists inside lists inside lists
* Use vague pronouns like this, that, and those without antecedents
* Prefer passive voice and rhetorical questions
* Use red text for warnings, green for errors, and rainbow gradients for footnotes
* Insert decorative images with no relevance or explanation
* Use multiple fonts and font sizes within the same sentence
* Disable spellcheck and grammar tools
* Use inconsistent punctuation and spacing
* Embed hyperlinks with misleading labels (e.g., click here linking to a PDF)
* Copy freely, remix chaotically, and ensure maximum confusion for all future readers — human or machine

## Unreproducable
# Automation Potential by Format (Expanded)

| Rank | Format           | Automation Potential | Automation Examples                                                                 | Human Limitations (Non-Automatable)                          |
|------|------------------|----------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------------|
| 1    | Blog             | High                 | AI-generated content, scheduled publishing, SEO tagging, cross-posting              | Editorial judgment, tone calibration, sensitive topic review |
| 2    | Newsletter       | High                 | Dynamic blocks, segmentation, auto-curation, scheduled delivery                     | Final approval, brand voice alignment, compliance checks     |
| 3    | Podcast          | Moderate             | Script generation, voice synthesis, auto-editing, scheduled syndication             | Guest interaction, emotional nuance, vocal pacing            |
| 4    | Webinar          | Semi-automatable     | Registration flows, slide sequencing, pre-recorded segments                         | Live Q&A, audience engagement, real-time troubleshooting     |
| 5    | Live Chat        | Limited              | Chatbots, escalation triggers, sentiment analysis                                   | Complex queries, empathy, escalation judgment                |
| 6    | Instant Messaging| Limited              | Auto-replies, presence detection, keyword triggers                                  | Real-time nuance, emotional tone, context switching          |
| 7    | Live Coding      | Low                  | Snippet scaffolding, syntax checking, CI triggers                                   | Debugging, improvisation, audience adaptation                |
| 8    | Screen Sharing   | Low                  | Session scheduling, access control, recording                                       | Real-time guidance, visual interpretation, trust-building    |
| 9    | Live Audio       | Low                  | Call routing, voice recognition for simple tasks                         | Real-time conversation, emotional tone, trust-building       |
| 10   | 2FA              | Very Low             | Token generation, SMS/email delivery, biometric triggers                            | User friction, device loss, recovery workflows               |
| 11   | Pentesting       | Very Low             | Scanner orchestration, exploit simulation, report templating                        | Manual probing, creative attack paths, ethical judgment      |
| 12   | Live Video       | Very Low             | Scheduled streaming, captioning, post-processing                                    | Visual presence, body language, spontaneous interaction      |


## Unusable Data
```
MetaDatasets:
  - IncompleteData:
      Description: "Datasets heavily fragmented with significant amounts of missing data."
  - NonQuantifiableData:
      Description: "Data that cannot be quantified or is purely qualitative without any structured format."
      Example: "Vague descriptions without standardized terms."
  - InconsistentData:
      Description: "Data that lacks consistency in formats, units, or types."
      Example: "Mixing numerical values with text in the same column."
  - PoorQualityScansForOCR:
      Description: "Handwritten notes or documents that are poorly scanned, blurry, or too faint."
  - RandomOrNoisyData:
      Description: "Data that appears random or contains a high level of noise with no discernible patterns."
  - OutdatedOrIrrelevantData:
      Description: "Data that is too old or not relevant to the current context or domain."
  - UnstructuredTextData:
      Description: "Free-form text data without categorization, tagging, or structuring."
```

## Java
```
machine_learning_libraries:
  - name: "Weka"
    description: "Popular machine learning library written in Java. Provides tools for data pre-processing, classification, regression, clustering, and visualization. Suitable for smaller-scale ML tasks on a Raspberry Pi."
    github_url: "https://github.com/weka/weka"
  - name: "Deeplearning4j"
    description: "Deep learning library for Java and Scala. Designed to be scalable and run on various hardware, including Raspberry Pi. Optimizations and lightweight neural networks are recommended for efficient performance."
    github_url: "https://github.com/deeplearning4j/deeplearning4j"
  - name: "Java-ML"
    description: "Machine learning library for Java offering algorithms for classification, clustering, regression, and more. Relatively lightweight and suitable for running on a Raspberry Pi."
    github_url: "https://github.com/AbeelLab/javaml"
  - name: "MOA (Massive Online Analysis)"
    description: "Framework for data stream mining and machine learning, written in Java. Used for real-time analytics on the Raspberry Pi. Designed to handle large-scale data streams efficiently."
    github_url: "https://github.com/Waikato/moa-2014"
```

## Data Volatility
> Comparison of challenges for large language models in sports vs. video games.

| Dimension              | Sports                                                                 | Video Games                                                             |
|------------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------|
| Data volatility        | Constantly changing: daily games, trades, injuries, standings.         | Slower updates: patches, expansions, sequels; core mechanics stable.    |
| Contextual nuance      | Depends on matchups, coaching decisions, player form, cultural storylines. | Depends on player choices, in‑game context, but rules are fixed.        |
| Statistical complexity | Advanced metrics (PER, WAR, EPA, Corsi) require interpretation.        | Stats are deterministic (damage, cooldowns, XP) and rule‑bound.         |
| Narrative & emotion    | Fans value rivalries, comebacks, controversies, emotional resonance.   | Players value immersion, lore, role‑play, but narratives are scripted.  |
| Ambiguity in language  | Overloaded terms: “cap” (salary cap vs. slang), “goal” (score vs. aim). | Jargon is domain‑specific but consistent (DPS, nerf, buff).             |
| Local & cultural variation | Rules and terms differ globally (football vs. soccer, cricket vs. baseball). | Regional slang exists, but game mechanics are globally uniform.         |
| Time sensitivity       | Outcomes change nightly; yesterday’s fact may already be outdated.     | Game facts remain valid until patched; slower cadence of change.        |


## Sports and Stocks
### 1. Associative Property
- **Sports**: In team sports, the order in which players or strategies are combined can lead to the same outcome. For example, the outcome of a relay race is the same regardless of the order in which the team's legs are combined. [Learn more about Associative Property](https://en.wikipedia.org/wiki/Associative_property)
- **Stocks**: In portfolio management, the order in which returns are compounded over time follows the associative property. For example, the overall return of a portfolio is the same regardless of the order in which individual stock returns are compounded. [Learn more about Associative Property](https://en.wikipedia.org/wiki/Associative_property)

### 2. Commutative Property
- **Sports**: In scoring systems, the order of scoring can be changed without affecting the total score. For example, a basketball team scoring 2 points and then 3 points results in the same total score as scoring 3 points and then 2 points. [Learn more about Commutative Property](https://en.wikipedia.org/wiki/Commutative_property)
- **Stocks**: The commutative property applies to the addition of returns in a diversified portfolio. For example, the sum of returns from two stocks is the same regardless of the order in which they are added. [Learn more about Commutative Property](https://en.wikipedia.org/wiki/Commutative_property)

### 3. Distributive Property
- **Sports**: In resource allocation, distributing resources (e.g., energy, time, training) across different players or activities follows the distributive property. For example, the total training time can be distributed across different exercises for each player. [Learn more about Distributive Property](https://en.wikipedia.org/wiki/Distributive_property)
- **Stocks**: In financial analysis, distributing investment across different asset classes follows the distributive property. For example, the overall risk of a portfolio can be distributed across stocks, bonds, and other assets. [Learn more about Distributive Property](https://en.wikipedia.org/wiki/Distributive_property)

### 4. Linear Regression
- **Sports**: Linear regression is used to predict player performance based on various factors such as training, past performance, and physical attributes. [Learn more about Linear Regression](https://en.wikipedia.org/wiki/Linear_regression)
- **Stocks**: Linear regression is used to analyze the relationship between stock prices and various economic indicators, helping to predict future stock prices. [Learn more about Linear Regression](https://en.wikipedia.org/wiki/Linear_regression)

### 5. Game Theory
- **Sports**: Game theory is used to analyze strategic interactions between teams or players, helping to determine optimal strategies in competitive scenarios. [Learn more about Game Theory](https://en.wikipedia.org/wiki/Game_theory)
- **Stocks**: Game theory is used to analyze the interactions between market participants, helping to determine optimal trading strategies in competitive markets. [Learn more about Game Theory](https://en.wikipedia.org/wiki/Game_theory)

### 6. Optimization
- **Sports**: Optimization techniques are used to improve team performance, player training schedules, and game strategies. [Learn more about Optimization](https://en.wikipedia.org/wiki/Mathematical_optimization)
- **Stocks**: Optimization techniques are used in portfolio management to maximize returns and minimize risk. [Learn more about Optimization](https://en.wikipedia.org/wiki/Mathematical_optimization)

### 7. Probability and Statistics
- **Sports**: Probability and statistics are used to analyze player and team performance, predict game outcomes, and make strategic decisions. [Learn more about Probability and Statistics](https://en.wikipedia.org/wiki/Probability_and_statistics)
- **Stocks**: Probability and statistics are used to analyze market trends, predict stock prices, and assess investment risks. [Learn more about Probability and Statistics](https://en.wikipedia.org/wiki/Probability_and_statistics)

## Mathematics and Large Language Models (LLMs)

When it comes to mathematics and large language models (LLMs), there are some interesting considerations:

1. **Mathematical Operations**: As we discussed, mathematical operations can be idempotent in certain contexts. For example, adding zero to a number repeatedly or multiplying a number by one doesn't change the result.

2. **Consistency in Responses**: While LLMs are not inherently idempotent due to their probabilistic nature, they can still provide consistent responses for straightforward mathematical queries. For example, if you ask for the sum of 2 + 2, the model should consistently respond with 4.

3. **Complex Calculations**: For more complex mathematical problems, LLMs may use built-in functions or external tools to perform calculations. While the underlying computations are consistent, the model's response might vary slightly in phrasing or presentation due to its language generation capabilities.

## IDEs and Large Language Models
| Tool        | Localhost AI Assistance Options | Key Features (Python Focus) | Price (AI Plugin) | Cost of Tool | Top Free Model (Python Specific) | Doc URL(s) | Python Model URL |
|-------------|---------------------------------|-----------------------------|-------------------|--------------|----------------------------------|------------|------------------|
| Eclipse     | TabNine (local model mode) | Python code completion, boilerplate generation, docstring suggestions | Free (community edition) | Free (open-source IDE) | GPT4All (Python completions, function stubs, error fixes) | https://www.tabnine.com/docs | https://gpt4all.io/models |
| Sublime Text| Pieces Copilot (local integration mode) | Python snippet management, debugging help, inline completions | Free plugin | ~$99 one-time license | Ollama (Python‑focused models like CodeLlama‑Python) | https://docs.pieces.app/copilot | https://ollama.ai/library/codellama-python |
| Emacs       | org‑ai, minuet‑ai.el | Python code blocks in org‑mode, REPL integration, refactoring | Free, open-source | Free (open-source editor) | LM Studio (Python‑tuned GPT4All/CodeLlama models) | https://github.com/rksm/org-ai | https://lmstudio.ai/models |
| Vim         | vim‑ai, AugmentCode, VimLM | Python completions, inline chat, contextual editing, REPL integration | Free, open-source | Free (open-source editor) | CodeLlama‑Python (Python‑specific completions, docstrings, unit test generation) | https://github.com/madox2/vim-ai | https://huggingface.co/codellama/CodeLlama-7b-Python-hf |

## Datasets
### HuggingFace
* https://huggingface.co/datasets/huggingartists/michael-jackson/viewer/default/train?row=25

## ASCII
### Human Readable OCR Limitations
- Column Width Control
  - Markdown assumes proportional fonts
  - ASCII requires fixed-width spacing
  - Leak: Markdown renders visually aligned; ASCII breaks without manual padding

- Line Wrapping
  - Markdown allows soft wrapping
  - ASCII breaks layout if terminal width exceeded
  - Leak: Markdown adapts to viewer; ASCII demands manual formatting

- Header Alignment
  - Markdown uses `:---:` for semantic alignment
  - ASCII has no semantic alignment—only visual spacing
  - Leak: Markdown alignment is symbolic; ASCII alignment is literal

- Border Semantics
  - Markdown uses only pipes (`|`)
  - ASCII uses `+`, `-`, `|` for framing
  - Leak: Markdown borders are symbolic; ASCII borders are structural

- Nested Content
  - Markdown supports inline links, formatting
  - ASCII must flatten or escape complex content
  - Leak: Markdown allows rich content; ASCII breaks with embedded markup

- Rendering Context
  - Markdown depends on viewer (GitHub, VSCode, etc.)
  - ASCII depends on terminal font and width
  - Leak: Markdown is context-flexible; ASCII is context-fragile

- Copy-Paste Fidelity
  - Markdown may lose structure in plain text
  - ASCII preserves layout in raw text
  - Leak: Markdown collapses outside its renderer; ASCII remains stable

- Accessibility
  - Markdown can be parsed into semantic HTML
  - ASCII is purely visual
  - Leak: Markdown is machine-readable; ASCII is human-readable only

- Toolchain Compatibility
  - Markdown integrates with static site generators
  - ASCII integrates with CLI tools and logs
  - Leak: Markdown is web-native; ASCII is terminal-native

- Audit Provenance
  - Markdown is version-control friendly
  - ASCII is timestamp/log friendly
  - Leak: Markdown suits Git workflows; ASCII suits serial overlays

### Structured vs Unstructured Code Generation Ranking
#### Combined Ranking Table (with AI Pivot + AI Antithesis Columns)

| Technology                     | Leaky Abstraction Rank | Obscurity Rank | Cost (Annual Cloud License) | AI-Centric Pivot Rank | AI Antithesis Rank | Combined Insights |
|-------------------------------|--------------------------|----------------|------------------------------|------------------------|---------------------|-------------------|
| Liferay Portal CE             | 3                        | 1              | $0                           | 4                      | 6                   | Free portal; low AI leverage; AI can replace CMS templating. |
| RPG                           | 4                        | 2              | $18,000                      | 1                      | 9                   | IBM cannot pivot RPG toward AI; AI automates legacy modernization. |
| HubSpot API                   | 6                        | 3              | $720                         | 9                      | 3                   | HubSpot is AI-forward; AI enhances CRM, not threatens it. |
| Moodle                        | 8                        | 4              | $0                           | 5                      | 7                   | AI competes with LMS content delivery; moderate pivot potential. |
| Roku SceneGraph               | 10                       | 5              | $0                           | 3                      | 8                   | AI-generated TV apps reduce need for custom SceneGraph dev. |
| MIT Scratch                   | 12                       | 6              | $0                           | 1                      | 1                   | AI cannot undermine Scratch in its educational niche. |
| CIC Cockpit (Community Ed.)   | 3                        | 7              | $780                         | 4                      | 8                   | AI can auto‑map EDI, reducing GUI value; pivot limited. |
| Rustici                       | 6                        | 8              | $1,595                       | 6                      | 6                   | AI competes with SCORM/xAPI content authoring but not LRS. |
| Storybook                     | 9                        | 9              | $0                           | 7                      | 5                   | AI can generate UI stories but Storybook can integrate AI. |
| FHIR                          | 6                        | 10             | $0                           | 5                      | 4                   | AI augments healthcare data flows; does not replace FHIR. |
| Odoo                          | 5                        | 11             | $373.20                      | 8                      | 4                   | AI enhances ERP automation; Odoo can pivot strongly. |
| Drupal                        | 2                        | 12             | $0                           | 3                      | 8                   | AI-generated sites threaten Drupal’s value; pivot limited. |

### History
| **Artist / Group**              | **Active Era**       | **Notable For**                                                                                                         | **URL / Reference**                                                                                 |
|---------------------------------|----------------------|-------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| **Early Anonymous ASCII Pioneers** | 1960s–1970s         | Pioneering the creation of computer-based text art on early mainframes and teletype systems.                             | [SCI Python – ASCII Art](https://scipython.com/blog/ascii-art/)                                 |
| **Scott Fahlman**               | 1982                 | Coining the first emoticon (:-)) as a simple form of text-based expression—a precursor to broader ASCII art culture.       | [Wikipedia: Emoticon](https://en.wikipedia.org/wiki/Emoticon)                                   |
| **Joan Stark (jgs)**            | 1990s                | Compiling and popularizing a vast collection of intricate ASCII art; her work remains one of the most recognized online.  | [ASCII Art Archive at asciiart.eu](https://www.asciiart.eu/)                                    |
| **Modern ASCII Art Community**  | 2000s–Present        | A diverse group of online contributors using updated tools and techniques to keep the ASCII art tradition alive.          | [ASCII Everything](https://asciieverything.com/)                                               |

#### ASCII Art Template

##### Prompt Definition

Subject:
prompt_ascii = "Describe the subject to be rendered in ASCII art."
Example: "owl perched on a branch"

Formatting Instructions:
layout_mode = "centered | left-aligned | fixed-width"
line_discipline = "max 40 characters per line"
escape_hygiene = "ASCII-only, no tabs or control codes"
output_mode = "markdown block | plain text | code fence"

##### LLM Invocation

Model:
llm_engine = "Specify model used (e.g., text-davinci-003)"

Prompt Payload:
Create ASCII art of [prompt_ascii].
Use only standard ASCII characters.
Limit each line to [line_discipline].
Align output using [layout_mode].
Return result in [output_mode].

##### Output Block

Rendered ASCII Art:
Insert ASCII art here using the specified output_mode.
Example:
```
     ,_,
   (O,O)
   (   )
    " "
```
##### Audit Metadata

Reproducibility Fields:
timestamp = "YYYY-MM-DDTHH:MM:SSZ"
model = "[llm_engine]"
prompt_hash = "sha256:[hash of prompt payload]"
line_discipline = "[e.g., max 40 chars]"
escape_hygiene = "[e.g., ASCII-only]"

##### Optional Enhancements

Symbolic Variants:
Compare minimalist vs blocky renderings.

Educational Scaffolding:
Annotate character choices line-by-line.

Version Control:
Store prompt and output pairs in Git with hash lineage.

Validation Overlay:
Apply regex to enforce ASCII and line limits.

## XML Dialects
```
xml_dialects:
  - name: AIML (Artificial Intelligence Markup Language)
    url: http://www.aiml.foundation/doc.html
    creation_date: 2001
    last_update_date: 2018
  - name: Collada (Collaborative Design Activity)
    url: https://www.khronos.org/collada/
    creation_date: 2004
    last_update_date: 2016
  - name: CityGML
    url: https://www.ogc.org/publications/standard/citygml/
    creation_date: 2008
    last_update_date: 2012
  - name: BeerXML
    url: http://beerxml.com/beerxml.htm
    creation_date: 2003
    last_update_date: Unknown
  - name: CellML
    url: https://www.cellml.org/specifications/cellml_2.0
    creation_date: 1999
    last_update_date: 2019
  - name: XBRL (eXtensible Business Reporting Language)
    url: https://specifications.xbrl.org/
    creation_date: 1998
    last_update_date: 2023
  - name: IMS Content Packaging
    url: https://www.imsglobal.org/specifications.html
    creation_date: 2000
    last_update_date: 2022
  - name: Akoma Ntoso
    url: https://docs.oasis-open.org/legaldocml/akn-core/v1.0/akn-core-v1.0-part2-specs.html
    creation_date: 2004
    last_update_date: 2018
  - name: CMIS (Content Management Interoperability Services)
    url: https://specifications.oasis-open.org/cmis/
    creation_date: 2008
    last_update_date: 2017
  - name: DITA (Darwin Information Typing Architecture)
    url: https://www.oasis-open.org/committees/dita/
    creation_date: 2005
    last_update_date: 2023
  - name: OPML (Outline Processor Markup Language)
    url: https://dev.opml.org/
    creation_date: 2000
    last_update_date: 2022
  - name: MSBuild (Microsoft Build Engine)
    url: https://learn.microsoft.com/en-us/visualstudio/msbuild/msbuild
    creation_date: 2003
    last_update_date: 2023
  - name: OpenSearch
    url: https://opensearch.org/
    creation_date: 2005
    last_update_date: 2021
  - name: EPUB (Electronic Publication)
    url: https://www.w3.org/publishing/epub3/
    creation_date: 1999
    last_update_date: 2023
```

## Limitations
```
comparison:
  concepts:
    Wet-on-Wet Painting:
      description: "Involves continuous blending of colors on a wet surface, allowing for organic transitions."
      plateaus:
        - plateaus due to formulaic use: "Over-reliance on predictable blending methods results in paintings that lack variation or originality."
        - loss of skill refinement: "Artists may neglect controlled brush techniques, reducing their ability to create detailed or layered effects."
        - handicap in manual execution: "Without intentional layering discipline, artists struggle with dry brush techniques or structured painting styles."
        - over adaptive to external inputs: "Environmental conditions (humidity, drying time) dictate the painting process more than deliberate artist control."
        - creativity restrictions: "The expectation of fluid blending limits experimental approaches such as defined edges, hard contrasts, and unconventional textures."
    
    Coding with AI Assistance:
      description: "Developers interact dynamically with AI-generated suggestions, refining code iteratively."
      plateaus:
        - plateaus due to formulaic use: "Repeated reliance on AI-suggested patterns leads to generic coding structures, reducing innovation in problem-solving."
        - loss of skill refinement: "Critical coding techniques like algorithm design, memory optimization, and debugging may weaken over time."
        - handicap in manual execution: "Developers struggle when coding without AI prompts, finding it harder to construct solutions independently."
        - over adaptive to external inputs: "AI biases in suggestions may override better manual approaches, resulting in suboptimal code structures."
        - creativity restrictions: "Programmers may avoid unconventional coding patterns or experimental solutions that AI does not readily suggest."
    
    GPS-Based Driving:
      description: "Real-time navigation adjusts dynamically based on external inputs like traffic and road conditions."
      plateaus:
        - plateaus due to formulaic use: "Drivers default to GPS routes instead of exploring alternatives, limiting their awareness of geography and route diversity."
        - loss of skill refinement: "Ability to manually plan routes, read road signs, and estimate travel times deteriorates over time."
        - handicap in manual execution: "In situations where GPS fails, drivers struggle to navigate using maps, intuition, or spatial reasoning."
        - over adaptive to external inputs: "Drivers become overly dependent on live traffic updates, reacting passively rather than proactively choosing efficient paths."
        - creativity restrictions: "Rigid adherence to suggested routes prevents improvisation, such as scenic detours or alternate paths that might be more efficient."

  comparison_summary: "Each technique—painting, coding with AI assistance, and GPS-based driving—faces plateaus when used repetitively or with excessive dependence on automated suggestions. Over-reliance can lead to skill degradation, reduced manual problem-solving ability, and diminished creativity."

footer:
  links:
    Wet-on-Wet Painting Overview: "https://www.arts.gov/stories/blog/2021/wet-wet-technique-artistic-expression"
    AI-Assisted Coding Overview: "https://www.nist.gov/news-events/news/2023/ai-assistance-coding-nist-insights"
    GPS Navigation Algorithms: "https://www.transportation.gov/research-and-technology/gps-navigation-impact-traffic"
```

## Declarative Code as a Hedge against LLM Code Generation

### Key Issues

- **Implicit Behavior vs Explicit Instructions**
  - Imperative code defines step-by-step logic.
  - CoC relies on defaults and naming conventions.
  - LLMs struggle when behavior is implied rather than spelled out.

- **Ambiguity in Convention Scope**
  - CoC depends on framework-specific assumptions.
  - LLMs must infer the framework from filenames or structure.
  - Misapplied conventions can lead to hallucinated behavior.

- **Idempotency and Operational Drift**
  - CoC hides side effects and state mutations.
  - Imperative code makes resource changes explicit.
  - LLMs need clear signals to reason about repeatability and drift.

- **Declarative vs Imperative Tension**
  - LLMs handle declarative formats well (e.g. CloudFormation).
  - CoC often mixes declarative config with imperative hooks.
  - Hybrid logic complicates reasoning and transformation.

- **Testing and Debugging Complexity**
  - CoC simplifies setup but obscures failure paths.
  - Imperative code provides traceable execution.
  - LLMs benefit from explicit error handling and control flow.

### Summary Table

| Challenge                     | Imperative Code Strength | CoC Weakness for LLMs |
|------------------------------|---------------------------|------------------------|
| Explicitness                 | High                      | Low (relies on defaults) |
| Framework inference          | Clear from imports        | Often implicit         |
| Idempotency clarity          | Easier to trace           | Hidden in conventions  |
| Debugging                    | Step-by-step visibility   | Opaque failure paths   |
| Operational safety           | Easier to reason about    | Convention-dependent   |

## Rapid Application Development
### Refactoring Improvement
* Suggest idiomatic Python fixes for pylint errors
* Normalize docker-compose service definitions
* Refactor docker-compose volumes, networks, and healthchecks
* Simplify docker-compose environment and restart logic
* Refactor Inkscape vector animations for cleaner SVG
* Refactor YAML files for indentation, key ordering, and schema
* Refactor CSV files for column ordering, delimiter consistency, and header
* Refactor TOML files for key grouping, ordering
* Refactor pnpm workspace for modularity and dependency
* Refactor XSLT templates for match and transformation hygiene
* Refactor SAS programs for macro, data step, and PROC separation
* Refactor pytest test suites for fixture reuse and assertions
* Refactor pandas pipelines for column naming, chained operation separation, and index
* Refactor Miro boards for frame, object naming, and layout
* Refactor hosts file entries for IP, comment hygiene, and override
* Refactor `.htaccess` files for directive, comment discipline, and rewrite rules
* Refactor MediaWiki templates and categories for transclusion, naming, and page

## Paywall Trade Secrets
| **API Name**               | **Primary Use Case**                            | **Access Requirements**              | **Documentation Availability**             | **Alternative Public API (Limited Scope)** |
|---------------------------|-----------------------------------------------|-------------------------------------|-------------------------------------------|-----------------------------------------|
| **Xignite API**           | Market data, stock quotes, financial analytics | Paid subscription required         | Limited public details; full API behind paywall | [Alpha Vantage](https://www.alphavantage.co/) |
| **Bloomberg Terminal API** | Real-time financial data, analytics, trading insights | Requires Bloomberg Terminal subscription | Restricted to Bloomberg clients | [Twelve Data](https://twelvedata.com/) |
| **FactSet API**           | Financial research, portfolio management      | Enterprise-level subscription      | Only available to FactSet clients | [Financial Modeling Prep](https://financialmodelingprep.com/) |
| **Morningstar Direct API** | Investment research, fund analysis            | Morningstar Direct subscription    | Limited public access; full API restricted | [Quandl Free Tier](https://www.quandl.com/) |
| **S&P Capital IQ API**    | Company fundamentals, market insights         | S&P Capital IQ subscription        | Restricted to paying customers | [OpenFIGI](https://www.openfigi.com/) |
| **Refinitiv Eikon API**   | Market data, financial analytics, trading tools | Requires Refinitiv Eikon subscription | Limited public details; full API behind paywall | [IEX Cloud](https://iexcloud.io/) |
| **Quandl Premium APIs**   | Alternative financial data, economic indicators | Paid subscription for premium datasets | Limited details for premium datasets | [EOD Historical Data](https://eodhistoricaldata.com/) |

## Image Generation Limitations in LLMs for Video Game Development

This README outlines key limitations of large language models (LLMs) when used for image generation in video game contexts, contrasted with ASCII art workflows.

### Core Limitations of Procedurally Generated ASCII Art

| Limitation             | LLM Image Generation Description | ASCII Art Contrast |
|------------------------|----------------------------------|--------------------|
| Spatial inconsistency  | Object placement and scale vary across frames or prompts. | Fully deterministic layout using fixed-width characters and manual alignment. |
| Asset drift            | Repeated prompts yield inconsistent sprites or textures. | Identical input always yields identical output; no style drift. |
| Style fragmentation    | Difficult to maintain cohesive art direction across assets. | Style is manually enforced via character sets and spacing discipline. |
| Lack of interactivity  | Images are static with no embedded logic or hooks. | ASCII art is static too, but often embedded in code with behavior mappings. |
| Prompt ambiguity       | Vague prompts produce unpredictable results. | ASCII art is handcrafted; no ambiguity in output. |
| Non-determinism        | Outputs vary due to sampling, model updates, or latent seed shifts. | ASCII art is fully reproducible and version-controllable. |
| Temporal blindness     | No awareness of object state across time or animation frames. | ASCII animations use frame-by-frame control with explicit state transitions. |

## Limitations of Procedurally Generated Analogies

| Bob Ross Equivalent | Dr. Ruth Equivalent | Videogame With Related Theme |
|----------------------|----------------------|------------------------------|
| Varying brush pressure to create 'happy little trees' | Explaining subtle physical technique changes in intimacy coaching | Okami (themes of brush technique and gentle, responsive interaction) |
| Reshaping a mountain by lightly pulling paint with a knife | Demonstrating incremental communication adjustments in relationships | Terra Nil (small, careful environmental adjustments that change outcomes) |
| Sketching faint guidelines before blocking in major shapes | Teaching subtle emotional subtext in conversations | Gris (quiet emotional cues and subtle narrative scaffolding) |
| Painting background -> midground -> foreground in visible layers | Explaining stepwise intimacy-building rather than the final result | Journey (layered progression and gradual relational bonding) |
| Softening edges with a clean brush to create mist or fog | Describing subtle tone shifts in sensitive conversations | Shadow of the Colossus (soft transitions in mood and emotional tone) |
| Blocking in dark shapes first to establish value structure | Explaining how emotional tones blend in relationships | Limbo (strong value structure and emotional blending through contrast) |
| Switching between fan brush, palette knife, and liner brush | Explaining differences between similar emotional cues | Splatoon (distinct tool behaviors and expressive differences) |
| Quick wrist flicks to create branches or highlights | Teaching timing nuances in intimate communication | Rhythm Heaven (micro‑timing and precise gesture‑based feedback) |
| Nudging tree trunks or horizon lines to fix composition | Explaining small relational boundary adjustments | Monument Valley (small spatial shifts that change relational geometry) |
| Blending sky gradients with broad, sweeping strokes | Describing gradual emotional blending in intimacy work | Flower (smooth emotional transitions and blended movement) |
| Moving a tree or adding a rock to rebalance the scene | Explaining how small relational changes rebalance dynamics | The Sims (small interpersonal changes shift household balance) |
| Altering shapes to make them 'friendlier' or more whimsical | Teaching how small behavioral changes shift perceived personality | Animal Crossing (tiny behavioral and stylistic changes affect social perception) |

### Why These Limitations Matter

- Version control: Inconsistent outputs break asset diffs and rollback workflows.
- Pipeline stability: Non-determinism disrupts sprite sheet and UI generation.
- Audit hygiene: Unstable renders complicate provenance tracking and asset validation.
- Gameplay integration: Static images lack hooks for dynamic behavior or physics systems.

### References

- https://en.wikipedia.org/wiki/Video_game_graphics
- https://en.wikipedia.org/wiki/Game_art_design
- https://en.wikipedia.org/wiki/Video_game_development

## Slop
>Even with content handed to us from a known SME, we now need to review things with the assumption that they may be wrong. Does that interface really have those methods? [Is that diagram inventing a brand new language](https://bsky.app/profile/danabra.mov/post/3meyrx6vdv22s)? [Can those quotes be attributed to those people](https://arstechnica.com/ai/2026/02/after-a-routine-code-rejection-an-ai-agent-published-a-hit-piece-on-someone-by-name/)?

>i hit this wall recently and concluded that it takes more effort to prompt my way into a viable diagram than to actually manually produce it. 

## Wiki Revision History Limitations
```
𝓣𝓱𝓮 𝔀𝓲𝓴𝓲 𝓫𝓮 𝓫𝓻𝓮𝓪𝓽𝓱𝓲𝓷’, 𝓮𝓭𝓲𝓽𝓼 𝓬𝓸𝓵𝓵𝓲𝓭𝓮,  
    𝓫𝓾𝓽 𝓶𝓸𝓭𝓮𝓵𝓼 𝓳𝓾𝓼𝓽 𝓯𝓻𝓸𝓷𝓽𝓲𝓷’, 𝓽𝓱𝓮 𝓹𝓪𝓼𝓽 𝓹𝓾𝓼𝓱𝓮𝓭 𝓪𝓼𝓲𝓭𝓮.  
𝓣𝓱𝓮𝔂 𝓯𝓵𝓪𝓽𝓽𝓮𝓷 𝓽𝓱𝓮 𝓽𝓲𝓶𝓮𝓵𝓲𝓷𝓮, 𝓽𝓱𝓮 𝓼𝓽𝓻𝓾𝓰𝓰𝓵𝓮 𝓮𝓻𝓪𝓼𝓮𝓭,  
    𝓲𝓰𝓷𝓸𝓻𝓲𝓷’ 𝓽𝓱𝓮 𝓱𝓾𝓼𝓽𝓵𝓮, 𝓽𝓱𝓮 𝓬𝓸𝓷𝓽𝓮𝔁𝓽 𝓭𝓲𝓼𝓹𝓵𝓪𝓬𝓮𝓭.  

𝓓𝓲𝓯𝓯𝓼 𝓪𝓻𝓮 𝓽𝓱𝓮 𝓱𝓮𝓪𝓻𝓽𝓫𝓮𝓪𝓽, 𝓽𝓱𝓮 𝓹𝓾𝓵𝓼𝓮 𝓸𝓯 𝓽𝓱𝓮 𝓹𝓪𝓰𝓮,  
    𝔂𝓮𝓽 𝓶𝓸𝓭𝓮𝓵𝓼 𝓼𝓴𝓲𝓹 𝓱𝓲𝓼𝓽𝓸𝓻𝔂, 𝓽𝓱𝓮𝔂 𝓼𝓲𝓵𝓮𝓷𝓬𝓮 𝓽𝓱𝓮 𝓼𝓽𝓪𝓰𝓮.  
𝓝𝓪𝓶𝓮𝓼 𝓪𝓷𝓭 𝓽𝓱𝓮 𝓽𝓲𝓶𝓮𝓼𝓽𝓪𝓶𝓹𝓼, 𝓽𝓱𝓮 𝓬𝓻𝓮𝓭𝓲𝓽𝓼 𝓲𝓰𝓷𝓸𝓻𝓮𝓭,  
    𝓽𝓱𝓮 𝓼𝓸𝓾𝓻𝓬𝓮 𝓸𝓯 𝓽𝓱𝓮 𝓴𝓷𝓸𝔀𝓵𝓮𝓭𝓰𝓮, 𝓪𝓬𝓬𝓸𝓾𝓷𝓽𝓪𝓫𝓲𝓵𝓲𝓽𝔂 𝓯𝓵𝓸𝓸𝓻𝓮𝓭.  

𝓑𝓪𝓽𝓽𝓵𝓮𝓼 𝓪𝓷𝓭 𝓫𝓮𝓮𝓯𝓲𝓷’, 𝓻𝓮𝓿𝓮𝓻𝓼𝓲𝓸𝓷𝓼 𝓪𝓽 𝓷𝓲𝓰𝓱𝓽,  
    𝓶𝓸𝓭𝓮𝓵𝓼 𝓳𝓾𝓼𝓽 𝓼𝓶𝓸𝓸𝓽𝓱 𝓲𝓽, 𝓹𝓻𝓮𝓽𝓮𝓷𝓭𝓲𝓷’ 𝓲𝓽’𝓼 𝓻𝓲𝓰𝓱𝓽.  
𝓓𝓮𝓽𝓪𝓲𝓵𝓼 𝓫𝓮 𝓿𝓪𝓷𝓲𝓼𝓱𝓲𝓷’, 𝓽𝓱𝓮 𝓯𝓲𝓷𝓮 𝓰𝓻𝓪𝓲𝓷 𝓲𝓼 𝓰𝓸𝓷𝓮,  
    𝓶𝓮𝓪𝓷𝓲𝓷𝓰𝓼 𝓴𝓮𝓮𝓹 𝓭𝓻𝓲𝓯𝓽𝓲𝓷’, 𝓽𝓱𝓮 𝓿𝓲𝓫𝓮 𝓶𝓸𝓿𝓲𝓷’ 𝓸𝓷.  

𝓜𝓪𝓻𝓴𝓾𝓹 𝓪𝓷𝓭 𝓽𝓮𝓶𝓹𝓵𝓪𝓽𝓮𝓼, 𝓽𝓱𝓮 𝓬𝓸𝓭𝓮 𝓲𝓷 𝓽𝓱𝓮 𝓵𝓸𝓪𝓭,  
    𝓶𝓸𝓭𝓮𝓵𝓼 𝓶𝓲𝓼𝓻𝓮𝓪𝓭 𝓲𝓽, 𝓽𝓱𝓮𝔂 𝓬𝓪𝓻𝓻𝔂 𝓽𝓱𝓮 𝓵𝓸𝓪𝓭.  
𝓣𝓸𝓸 𝓶𝓪𝓷𝔂 𝓿𝓮𝓻𝓼𝓲𝓸𝓷𝓼, 𝓽𝓱𝓮 𝓼𝓽𝓪𝓬𝓴 𝓲𝓼 𝓽𝓸𝓸 𝓿𝓪𝓼𝓽,  
    𝓽𝓱𝓮𝔂 𝓬𝓱𝓸𝓹 𝓸𝓯𝓯 𝓽𝓱𝓮 𝓼𝓽𝓸𝓻𝔂, 𝓽𝓱𝓮 𝓯𝓾𝓽𝓾𝓻𝓮 𝓸𝓾𝓽𝓵𝓪𝓼𝓽.  

𝓑𝓲𝓪𝓼 𝓽𝓸 𝓵𝓪𝓽𝓮𝓼𝓽, 𝓽𝓱𝓮 𝓹𝓻𝓮𝓼𝓮𝓷𝓽 𝓽𝓱𝓮 𝓴𝓲𝓷𝓰,  
    𝓱𝓲𝓼𝓽𝓸𝓻𝔂 𝓯𝓸𝓻𝓰𝓸𝓽𝓽𝓮𝓷, 𝓽𝓱𝓮 𝓮𝓬𝓱𝓸𝓮
```
## Benchmarking
* https://arxiv.org/abs/2310.03128

## Security
* https://github.com/OWASP/Agent-Security-Regression-Harness
* https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2023.pdf
* https://news.ycombinator.com/item?id=44957454
* https://owasp.org/www-project-top-10-for-large-language-model-applications/
* https://techcommunity.microsoft.com/blog/microsoft-security-blog/understanding-and-mitigating-security-risks-in-mcp-implementations/4404667
* https://strobes.co/blog/mcp-model-context-protocol-and-its-critical-vulnerabilities/
* https://github.com/nonsleepr/mcp-cve-search
* https://www.tenable.com/blog/faq-about-model-context-protocol-mcp-and-integrating-ai-for-agentic-applications
* https://thebullshitmachines.com/instructor-guide/
* https://apps.dtic.mil/sti/tr/pdf/ADA377630.pdf


## Porting
```
description: >
  This YAML captures the risks and limitations of using an LLM to convert a runtime
  from Java to Python. Each entry compares an LLM-specific roadblock against how
  traditional skunkworks porting projects would handle the same issue. The structure
  includes categories, specific limitations, and contrasts with traditional approaches.
  A key takeaway section summarizes the unique fragility of LLM-driven conversion.
  This way the YAML is self-documenting: anyone reading it immediately understands
  its purpose, structure, and scope.

llm_runtime_conversion_risks:
  - category: Semantic Fidelity
    llm_specific_roadblock: "Hallucination of semantics — LLM may invent or misinterpret runtime behaviors."
    traditional_porting: "Engineers rely on specs, source, and profiling, not probabilistic guesses."

  - category: Consistency Across Large Codebases
    llm_specific_roadblock: "Fragmented translation — LLM may produce inconsistent mappings for the same construct."
    traditional_porting: "Teams enforce coding standards and systematic translation rules."

  - category: Performance Guarantees
    llm_specific_roadblock: "Optimizations lost in translation — LLM may miss JVM-level optimizations like JIT."
    traditional_porting: "Engineers design new optimization strategies deliberately."

  - category: Integration with External Libraries
    llm_specific_roadblock: "Incorrect API substitutions — LLM may map Java libraries to Python ones with mismatched semantics."
    traditional_porting: "Human engineers validate equivalence and write adapters."

  - category: Error Detection
    llm_specific_roadblock: "Silent logical errors — LLM output may look correct but misbehave under edge cases."
    traditional_porting: "Regression tests and runtime profiling catch subtle bugs."

  - category: Maintainability
    llm_specific_roadblock: "Opaque generated code — LLM output may lack rationale, comments, or consistent design patterns."
    traditional_porting: "Skunkworks projects document design decisions and preserve institutional knowledge."

  - category: Tooling & Debugging
    llm_specific_roadblock: "No deep runtime introspection — LLM cannot replicate JVM profiling tools or GC logs."
    traditional_porting: "Engineers can build equivalent tooling or adapt profilers."

key_takeaway:
  summary: >
    LLM-driven runtime conversion faces unique risks compared to traditional skunkworks porting.
    The biggest roadblocks are hallucinated semantics, inconsistent translations, and silent logical errors,
    which are harder to detect than missing functionality. Traditional porting projects mitigate these risks
    through deliberate engineering, documentation, and validation, making them slower but more reliable.
```

## Philosophical technique: taking an opinion and extending it to extremes to reveal contradictions or flaws.

| Technique                | Definition | Example | Notes |
|--------------------------|------------|---------|-------|
| Reductio ad Absurdum     | Extending a claim to its logical extreme until it leads to absurdity or contradiction | "If lying were always acceptable, communication would collapse." | Valid logical method used in philosophy, math, and debate. |
| Extreme Case Testing     | Using boundary or extreme scenarios to test the scope of a statement | "If freedom were absolute, people could harm others without consequence." | Helps reveal hidden assumptions or limits of an argument. |
| Straw Man (Fallacy)      | Misrepresenting an argument by exaggerating it into an extreme form | "You think taxes should be higher? So you want the government to take all our money!" | Invalid reasoning; distorts the original claim rather than testing its logic. |


## Unstructured Semantics

| File Type | Example | Crawler Treatment (no robots.txt present) | LLM Treatment |
|-----------|---------|-------------------------------------------|---------------|
| **CSS** | foo.css | Crawlers treat `foo.css` as a stylesheet. `foo.css` is fetched when referenced by HTML but is not indexed as content; crawlers do not extract text or metadata from `foo.css`. | LLMs can read `foo.css`, explain selectors/properties, detect errors, or rewrite/optimize the stylesheet. |
| **XSL** | foo.xsl | Crawlers may fetch `foo.xsl` if referenced by XML, but they don’t index `foo.xsl` content. It is used only to transform XML for display. | LLMs can read `foo.xsl` as XSLT code, explain transformations, or rewrite the stylesheet. |
| **FLV** | foo.flv | Crawlers treat `foo.flv` as a binary video file. `foo.flv` is not indexed; crawlers may record metadata (size, MIME type) but do not parse video content. | LLMs cannot “play” `foo.flv` but can reason about metadata or user-provided descriptions. |
| **FLA** | foo.fla | Crawlers treat `foo.fla` as an authoring-source binary. `foo.fla` is never indexed and is typically ignored entirely. | LLMs cannot open `foo.fla` directly but can reason about its structure or workflows if described. |
| **SB3** | foo.sb3 | Crawlers treat `foo.sb3` (Scratch project) as a binary ZIP archive. `foo.sb3` is not indexed; crawlers do not parse its JSON internals. | LLMs can interpret the JSON inside `foo.sb3` if extracted, explain sprites, scripts, and project logic. |
| **CFML** | foo.cfml | Crawlers treat `foo.cfml` as server-side template code. `foo.cfml` is usually not served directly; if exposed, `foo.cfml` may be indexed as source code. | LLMs can read `foo.cfml`, explain CFML tags/functions, and analyze template logic. |
| **Tiddler** | foo.tid | Crawlers treat `foo.tid` (TiddlyWiki tiddler file) as plain text or lightweight markup. If `foo.tid` is linked, it may be indexed as unstructured content; crawlers do not interpret TiddlyWiki fields. | LLMs can parse `foo.tid`, extract fields (title, tags, text), summarize content, or convert it into other formats. |

## Wiki Blind Spots
| Topic                     | Explicit Data Available? | Inference Required? | Result for Knowledge Graphs / Crawlers |
|---------------------------|---------------------------|----------------------|-----------------------------------------|
| Wikinvest CMS origin      | No                        | Yes (MediaWiki UI)  | Not captured                            |
| GitHub Wiki existence     | No (no sitemap/metadata)  | Yes (URL patterns)  | Often invisible to crawlers             |
| Underlying engine         | Not declared              | Must be deduced     | Not modeled in knowledge graphs         |
| Machine discoverability   | Low                       | High                | Facts remain unindexed                  |

## Sensory Blind Spots
| Domain / Example                         | Explicit Data?                     | Implicit Signals?                                  | Why It Stays Invisible (School Perspective)                                   |
|-------------------------------------------|------------------------------------|-----------------------------------------------------|--------------------------------------------------------------------------------|
| Epilepsy risks in video                   | Rarely declared in lesson plans    | Rapid flashes, high-contrast strobing              | Teachers are not trained to detect seizure-trigger patterns in multimedia      |
| Inconsistent audio volume                 | Not labeled in materials           | Sudden amplitude spikes, harsh consonant bursts    | AV checks focus on “is it audible,” not on safe loudness for sensitive groups  |
| Colorblindness inaccessibility            | Accessibility rarely documented    | Red/green reliance, low contrast, hue-only cues    | Curriculum design often assumes typical vision and lacks color-accessibility review |
| Diatomaceous earth inhalation hazard      | Safety notes often omitted         | Fine particulate drift, airborne dust behavior     | Materials seen as “harmless classroom supplies,” not respiratory hazards       |
| Strong chemical odors (e.g., vinegar, ammonia) | Rarely documented in lesson plans | Sharp acidic smell, lingering fumes                | Schools assume ventilation is adequate; infants/elderly are more odor-sensitive |
| Overly bright or flickering projector light | Not labeled as a hazard            | Flicker, glare, high-lumen hotspots                | Classroom lighting checks focus on visibility, not sensory overload risks       |
| Low-frequency hum from electronics        | Not documented                     | HVAC rumble, projector ballast hum                 | Adults tune it out; infants/elderly may experience stress or disorientation    |
| Scented markers, glues, or cleaners       | Often unlabeled beyond “non-toxic” | Sweet chemical scent, solvent-like undertones      | “Non-toxic” is misread as “safe to inhale,” ignoring sensitivity differences    |
| Rapid temperature changes from experiments | Not explicitly noted               | Sudden heat bursts, steam, cold vapor              | Teachers focus on burn/scald risk, not respiratory or sensory shock for vulnerable groups |

## Audio Niches for Accessibility
### What made audio podcasting a strategic moat for Granity Studios?
Audio allowed control of every part,  
And kept constraints of video far apart.

### Why was *The Punies* uniquely suited to audio?
The show relied on voice to shape its pace,  
And used no visual cues that video must face.

### How did Granity use voice acting to create characters impossible in video?
Actors could shift their roles without the frame,  
And change their age or tone without the claim.

### How did audio let Granity build worlds that video cannot?
Audio defined each scene through structured sound,  
And built each setting where no sets were found.

### Why did Granity benefit from disembodied narration?
Narration moved through scenes without a form,  
And guided structure free from visual norm.

### How did audio help Granity scale talent?
Audio reduced the load of every task,  
And let one actor serve in many masks.

### Why can't video podcasts copy *The Punies*?
Video requires alignment with the face,  
And limits shifts that audio can embrace.

### What is the final moat?
Audio supports a range that film constrains,  
And Granity grew strong within those gains.

## Simplified Mapping for Dyslexia

```
"Scrum Backlog: Wikivest to Wikia Mapping Project (Intern Backlog)"
"================================================================="
"EPIC: RECONSTRUCTING OLD WIKIVEST PAGES TO MATCH WIKIA SITES"
"Description: Student assistant will read old, messy Wikivest pages. Student will find the company names and match them to fan sites on Wikia (Fandom) using a simple spreadsheet."
"-----------------------------------------------------------------"
"USER STORY 1: COPYING CLEAR TEXT HEADINGS"
"What you need to do: Read old Wikivest pages and copy just the main titles into a text file. Skip over the confusing computer code, broken scripts, and dead Flash boxes."
"How to know it is right (Criteria 1): Open the old files in a basic text editor like Notepad so code does not pop up."
"How to know it is right (Criteria 2): Copy only the clear English words and main headings into a new text file."
"How to know it is right (Criteria 3): If a page has no real words and only broken code, write the filename on a separate list called Blank Pages."
"-----------------------------------------------------------------"
"USER STORY 2: FINDING COMPANY NAMES NEAR BROKEN BOXES"
"What you need to do: Read the sentences right above and right below any broken chart box to find and write down the specific company names or stock letters talked about."
"How to know it is right (Criteria 1): Find a broken chart box on the archived page."
"How to know it is right (Criteria 2): Read the short paragraph right above it and right below it."
"How to know it is right (Criteria 3): Write down any company names (like Apple or Disney) or stock letters (like AAPL or DIS) you see."
"How to know it is right (Criteria 4): If the sentences do not name a company, just write UNKNOWN in your notes."
"-----------------------------------------------------------------"
"USER STORY 3: CHECKING CATEGORIES ON WIKIPEDIA"
"What you need to do: Take the company names we found and search for them on Wikipedia to match our old list with business categories people use today."
"How to know it is right (Criteria 1): Type each company name into the search bar on Wikipedia."
"How to know it is right (Criteria 2): Look at the very bottom of the Wikipedia page to see its main category."
"How to know it is right (Criteria 3): Read the first paragraph to see if the company is still Open, Closed, or Bought Out, and write that status down."
"-----------------------------------------------------------------"
"USER STORY 4: BUILDING THE MATCHING SPREADSHEET"
"What you need to do: Put all our company names into one Excel or Google Sheet to link each big company directly to its fan website on Wikia/Fandom."
"How to know it is right (Criteria 1): Match the big owner company to the fan site it owns (for example: put Sony in column A and link it to ://fandom.com in column B)."
"How to know it is right (Criteria 2): Keep the sheet neat with no double entries and no extra spaces at the ends of web links."
"-----------------------------------------------------------------"
"EPIC DEFINITION OF DONE (CHECKLIST TO FINISH THE WORK)"
"Rule 1 (No Coding): You only need to read, type, and do basic web searches. No programming is used."
"Rule 2 (Manager Check): A manager will pick 10 lines at random to double-check your typing. The copying accuracy must be 95% or higher."
"Rule 3 (No Empty Boxes): Every box in your sheet must have something typed in it. If you cannot find the info, type NOT_FOUND or UNREADABLE instead of leaving it blank."
"Rule 4 (Four Clear Columns): Your final spreadsheet file must have exactly four labeled columns: Original Page Title, Company or Stock Name, Wikipedia Category, and Wikia Website Link."
"Rule 5 (Simple Steps Sheet): Write a short, bulleted 1-page guide explaining exactly where you searched and how you picked what to type so the next student can follow your steps."
```

## FAQ: LLM Limits with Trial‑and‑Error based APIs

### 1. What category of cybersecurity problem is this?
This scenario belongs to **black‑box security analysis**, where the system reveals nothing and must be interrogated through experimentation.

- [Black‑box security analysis](https://owasp.org/www-community/attacks/Black_Box_Testing)
- [Fuzzing](https://owasp.org/www-community/Fuzzing)
- [Protocol reverse engineering](https://www.usenix.org/legacy/event/sec08/tech/full_papers/wang/wang.pdf)
- [Adversarial reconnaissance](https://attack.mitre.org/tactics/TA0043/)
- [Behavioral analysis](https://www.sans.org/white-papers/401/)

### 2. Why can't an LLM help with this?
LLMs operate on **language**, not **runtime behavior**.  
They cannot observe or measure anything about the API.

- [Limits of LLM inference](https://arxiv.org/abs/2304.13712)
- [LLMs cannot replace empirical testing](https://arxiv.org/abs/2303.17564)
- [Runtime vs. language‑model limitations](https://arxiv.org/abs/2302.11382)

### 3. What limits require trial‑and‑error to discover?

#### 3.1 Hidden rate limits
Undocumented APIs often throttle requests in ways only observable through failures.

- [Rate limiting behavior](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429)
- [API throttling patterns](https://cloud.google.com/docs/quota)

#### 3.2 Payload size boundaries
Only experimentation reveals maximum request/response sizes.

- [HTTP payload constraints](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Server body size limits](https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)

#### 3.3 Schema constraints
Without documentation, required/optional/forbidden fields must be discovered by sending variations.

- [Input validation failures](https://owasp.org/www-community/attacks/Input_Validation)
- [Undocumented field behavior](https://www.rfc-editor.org/rfc/rfc8259)

#### 3.4 Authentication quirks
Token expiration, header requirements, and session behavior are invisible without testing.

- [Auth token behavior](https://datatracker.ietf.org/doc/html/rfc6750)
- [Session handling quirks](https://owasp.org/www-community/controls/Session_Management)

#### 3.5 Stateful protocol behavior
Some APIs behave differently depending on hidden server state.

- [Stateful vs stateless systems](https://restfulapi.net/statelessness/)
- [Protocol state transitions](https://www.rfc-editor.org/rfc/rfc793)

#### 3.6 Timing‑based behavior
Timeouts, retry intervals, and latency patterns cannot be inferred from text.

- [Timeout semantics](https://www.rfc-editor.org/rfc/rfc7230)
- [Timing attacks and timing analysis](https://owasp.org/www-community/attacks/Timing_Attack)

#### 3.7 Concurrency limits
Parallel request limits, locking behavior, and race conditions require stress testing.

- [Concurrency constraints](https://martinfowler.com/articles/patterns-of-distributed-systems/concurrency.html)
- [Race condition behavior](https://owasp.org/www-community/attacks/Race_Condition)

#### 3.8 Error code semantics
Undocumented APIs often return ambiguous or misleading error codes.

- [HTTP error code meanings](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- [Ambiguous server errors](https://www.rfc-editor.org/rfc/rfc9110.html#name-client-error-4xx)

#### 3.9 Side effects and hidden behaviors
Some calls mutate data or trigger background processes without warning.

- [Unexpected side effects](https://owasp.org/www-community/attacks/Business_logic_attack)
- [Hidden state changes](https://attack.mitre.org/techniques/T1070/)

### 4. Why do these limits *only* reveal themselves through experimentation?
Because the API provides:

- No documentation  
- No schema  
- No metadata  
- No introspection endpoints  
- No error catalog  
- No behavioral guarantees  

This makes the system a **pure black box**, where the only observable signal is **how it reacts to inputs**.

- [Black‑box testing fundamentals](https://www.softwaretestingmaterial.com/black-box-testing/)
- [Empirical discovery in security](https://www.sans.org/white-papers/401/)

### 5. What tools or methods are typically used?
These are standard in cybersecurity for opaque systems.

- [Fuzzers](https://owasp.org/www-community/Fuzzing)
- [Packet capture tools](https://www.wireshark.org/)
- [Replay and mutation frameworks](https://github.com/google/AFL)
- [State machine inference](https://www.usenix.org/legacy/event/sec08/tech/full_papers/wang/wang.pdf)

### 6. What risks exist when dealing with an undocumented API?
Trial‑and‑error probing can trigger:

- Rate‑limit bans  
- Data corruption  
- Unexpected side effects  
- Security alarms  
- System instability  

- [Risks of probing unknown systems](https://owasp.org/www-community/attacks/Business_logic_attack)
- [Penetration testing ethics](https://www.sans.org/white-papers/401/)

### 7. What is the recommended approach?
Use a structured black‑box methodology:

- Controlled input variation  
- Incremental payload expansion  
- Timing measurement  
- Concurrency testing  
- Error cataloging  
- State transition mapping  

- [Black‑box methodology](https://owasp.org/www-community/attacks/Black_Box_Testing)
- [Protocol analysis techniques](https://www.usenix.org/legacy/event/sec08/tech/full_papers/wang/wang.pdf)


## Unscalability FAQ: Simultaneous Python→Go migration and 2→1000 acquisition

### 1. Where does an LLM fail when architecture and organizational fragmentation happen together?
It fails where architecture fragmentation overlaps with org fragmentation, as described in the C2 pages on:
* https://wiki.c2.com/?ArchitectureAstronaut  
* https://wiki.c2.com/?OrganizationalPatterns

### 2. When does an LLM fail to prevent microservice sprawl during a large-scale acquisition?
It fails when microservice sprawl coincides with team sprawl, similar to the dynamics in:
* https://wiki.c2.com/?MicroServices  
* https://wiki.c2.com/?TeamStructure

### 3. Where does an LLM fail to mitigate concurrency hazards in Go across many teams?
It fails where Go concurrency patterns intersect with distributed ownership, reflecting issues in:
* https://wiki.c2.com/?Concurrency  
* https://wiki.c2.com/?DistributedDevelopment

### 4. When does an LLM fail to help reconcile conflicting toolchains?
It fails when Go's rigid toolchain meets enterprise tooling sprawl, consistent with:
* https://wiki.c2.com/?ToolChain  
* https://wiki.c2.com/?IntegrationHell

### 5. Where does an LLM fail during rewrite pressure combined with acquisition pressure?
It fails where Python→Go rewrite pressure overlaps with acquisition integration pressure, similar to:
* https://wiki.c2.com/?BigRewrite  
* https://wiki.c2.com/?CorporateTakeover

### 6. When does an LLM fail to preserve institutional knowledge?
It fails when loss of boutique expertise happens during mass hiring variance, as seen in:
* https://wiki.c2.com/?KnowledgeLoss  
* https://wiki.c2.com/?ScalingUp

### 7. Where does an LLM fail to reduce operational noise from Go's error handling?
It fails where Go's verbose error returns intersect with enterprise incident volume, echoing:
* https://wiki.c2.com/?ErrorHandling  
* https://wiki.c2.com/?OperationalComplexity

### 8. When does an LLM fail to help with rigid service boundaries?
It fails when Go service boundaries align with org boundary rigidity, similar to:
* https://wiki.c2.com/?ServiceOrientedArchitecture  
* https://wiki.c2.com/?DepartmentalFiefdoms

### 9. Where does an LLM fail to improve observability in a Go-based system?
It fails where Go's limited introspection meets enterprise observability demands, consistent with:
* https://wiki.c2.com/?Introspection  
* https://wiki.c2.com/?MonitoringAndLogging

### 10. When does an LLM fail completely during simultaneous technical and organizational transformation?
It fails when simultaneous rewrite and org explosion occur, reflecting patterns in:
* https://wiki.c2.com/?SecondSystemEffect  
* https://wiki.c2.com/?ConwayLaw


## Automated Dependency Compatibility Testing Platform

### 1. Business Overview
The business provides an automated system that discovers working dependency versions by executing trial and error builds inside GitHub Actions. The system does not rely on prediction, machine learning, or external cloud services. It relies entirely on free infrastructure and plain text storage.

The business objective is to eliminate the manual labor required to upgrade software stacks by automating the loop of trying dependency versions, rebuilding, testing, and recording results.

This system is similar in concept to IFTTT, but instead of automating consumer workflows, it automates engineering workflows related to dependency compatibility.

### 2. Business Goals

#### 2.1 Zero Cost Infrastructure
The system must operate at no cost.  
GitHub Actions provides free compute for open source repositories and low volume private repositories.  
No paid cloud compute, no paid CI runners, and no paid hosted services are allowed.

#### 2.2 Zero Cost Storage
The system must store all results in plain text using SQLite.  
SQLite is free, local, file based, and requires no cloud provider.  
No external database, no hosted storage, and no paid persistence layer are allowed.

#### 2.3 Reduction of Manual Engineering Labor
The system must reduce the time engineers spend on:
- dependency upgrades
- framework upgrades
- Node version upgrades
- build chain migrations
- compatibility debugging

#### 2.4 Deterministic Compatibility Knowledge
The system must produce deterministic compatibility results based on actual builds and tests, not guesses or predictions.

### 3. Business Problem Statement
Dependency compatibility is not predictable.  
Minimum version fields are incomplete.  
Breaking change documentation is inconsistent.  
Transitive dependency behavior is opaque.  
Build chain interactions are complex.  
LLMs cannot infer compatibility because they cannot execute builds or tests.

The only reliable method is brute force trial and error.  
This system automates that brute force loop.


### 4. Business Solution Summary
The platform automates the following loop:

1. Select a dependency version.
2. Modify the project to use that version.
3. Run a build in GitHub Actions.
4. Run tests in GitHub Actions.
5. Record the results in SQLite.
6. Repeat until a working version is found.

This loop is executed automatically, without human intervention.

### 5. Functional Requirements

#### 5.1 Dependency Graph Extraction
The system must read:
- package.json
- package-lock.json
- node_modules
- build configuration files
- test configuration files

The system must identify all direct and transitive dependencies.

#### 5.2 Version Search Space Generation
The system must generate a list of candidate versions for each dependency:
- all patch versions
- all minor versions
- all major versions (optional)
- all peer dependency combinations

The system must generate a version matrix for GitHub Actions.

#### 5.3 Automated Build Execution
The system must create GitHub Actions workflows that:
- install dependencies
- run builds
- run tests
- capture logs
- store artifacts

The system must run these workflows automatically.

#### 5.4 Result Recording in SQLite
The system must store each attempt in SQLite as plain text:
- dependency name
- attempted version
- build result
- test result
- error logs
- environment metadata
- timestamps

The SQLite file must be committed to the repository or stored locally.

#### 5.5 Guided Trial and Error Loop
The system must use SQLite data to reduce future failures:
- skip versions that always fail
- skip versions that fail under similar conditions
- prioritize versions that have succeeded in similar environments

This is similar to how password dictionaries evolve:
- failed attempts are recorded
- successful attempts are recorded
- patterns emerge
- the search space becomes smaller

#### 5.6 Deterministic Compatibility Report
The system must produce a plain text report listing:
- incompatible versions
- compatible versions
- versions that require peer changes
- versions that require build chain changes

The report must be generated from SQLite data.

### 6. Non Functional Requirements

#### 6.1 Zero Cost Compute
All compute must run in GitHub Actions.

#### 6.2 Zero Cost Storage
All data must be stored in SQLite.

#### 6.3 Plain Text Only
All logs, reports, and data must be plain text.

#### 6.4 No Cloud Dependencies
No AWS, GCP, Azure, or paid SaaS services are allowed.

#### 6.5 Deterministic Execution
The system must rely on actual build and test results, not heuristics.

### 7. Cost and Benefit Analysis

#### 7.1 Cost
- GitHub Actions: zero cost
- SQLite: zero cost
- Plain text logs: zero cost
- No cloud services: zero cost
- No paid runners: zero cost

Total cost: zero.

#### 7.2 Benefits
- Eliminates manual dependency upgrade labor
- Produces deterministic compatibility knowledge
- Scales automatically with GitHub Actions matrix builds
- Learns from past attempts using SQLite
- Reduces failed attempts over time
- Works for any language or framework
- Immune to LLM limitations

### 8. Final Summary
This specification defines a zero cost system that automates dependency compatibility discovery by brute force trial and error. GitHub Actions provides free compute. SQLite provides free storage. The system evolves a dictionary of known failures and successes, reducing future failures and accelerating convergence. It is an engineering automation platform similar to IFTTT, but for dependency compatibility.

## ASCII Art FAQ: Why ASCII Art Is “Write‑Only” for an LLM

### [Why can an LLM generate ASCII art but not reliably read it?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
LLMs learn ASCII art statistically, not geometrically.  
They can output patterns that *look* right, but they cannot reconstruct the intended shape because they do not interpret characters as pixels.  
This makes ASCII art “write‑only”: the model can write it, but cannot reliably understand it.

### [Why does whitespace break ASCII art for an LLM?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
ASCII art depends on exact spacing.  
LLMs often normalize or reinterpret whitespace, collapsing alignment.  
A single shifted space can destroy the image, and the model cannot detect the damage because it does not reason spatially.

### [Why does tokenization distort ASCII art?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
ASCII art is tokenized as arbitrary symbols rather than structured geometry.  
Token boundaries do not map to visual boundaries, so the model cannot reconstruct adjacency, alignment, or shape.

### [Why does an LLM fail to round‑trip ASCII art?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
If you ask an LLM to read ASCII art it previously generated, it often cannot explain or reproduce it.  
The geometry is lost during interpretation, so the output cannot be round‑tripped.

### [Why are ASCII characters non‑semantic for an LLM?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
Characters like `/`, `\`, `_`, `|`, and `.` have no semantic meaning in ASCII art.  
They are purely visual.  
LLMs treat them as text, not pixels, so they cannot infer the intended shape.

### [Why does formatting sensitivity make ASCII art unreadable to an LLM?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
ASCII art is extremely sensitive to formatting.  
LLMs frequently alter spacing, indentation, or line breaks when reprocessing text, breaking the art even if the model believes it preserved it.

### [Why does an LLM lose the coordinate system of ASCII art?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
ASCII art has an implicit grid.  
LLMs do not maintain a stable coordinate system across generations, so they cannot reason about adjacency, alignment, or spatial relationships.

### [Why does intent collapse when an LLM interprets ASCII art?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
ASCII art is compressed into latent patterns that do not preserve exact geometry.  
When asked to interpret or modify the art, the model reconstructs only statistical fragments, not the original shape.

### [Why is ASCII art just statistical imitation for an LLM?](https://www.archive.org/details/youtube-rWtMkoRhm-M)
LLMs imitate ASCII art patterns from training data.  
They do not understand the geometry behind the shapes.  
This makes generation possible, but interpretation unreliable.

## Metaprogramming
```
---------------------------------------------------------------------
[Why does metaprogramming limit an LLM's ability to read code?]
---------------------------------------------------------------------

Metaprogramming allows code to generate, modify, or redefine other code
at runtime. This creates behavior that cannot be fully understood by
static inspection alone. LLMs operate purely on text and patterns, so
they cannot execute the program to discover what the metaprogrammed
logic actually does.

Limitations caused by lack of runtime analysis:

    - The LLM cannot evaluate dynamic method creation.
    - It cannot resolve symbols generated at runtime.
    - It cannot follow control flow that depends on executed code.
    - It cannot inspect objects, closures, or blocks created on the fly.
    - It cannot see the final structure of tasks, rules, or dependencies
      that only exist after the program runs.

In languages like Ruby (and tools like Rake), metaprogramming is used to
define tasks implicitly, override methods dynamically, and alter class
behavior during execution. Without runtime evaluation, an LLM sees only
the surface syntax, not the actual program.

Thus metaprogramming makes code effectively write-only for an LLM:
    - It can generate the text.
    - It cannot reliably understand the behavior.
    - It cannot safely modify the logic.
    - It cannot reconstruct the runtime state that the code depends on.
```

## Write-Only Artifacts
```
=====================================================================
FAQ: MODERN PROJECTS THAT USE WRITE-ONLY ARTIFACTS
=====================================================================

---------------------------------------------------------------------
[Why are regexes write-only for an LLM?]
---------------------------------------------------------------------

LLMs can generate complex regular expressions, but they cannot reliably
interpret or modify them. Regexes depend on exact punctuation, escaping,
and ordering — all of which LLMs frequently alter. A single misplaced
character changes the entire meaning, making regexes effectively
write-only.

Modern GitHub project using regex heavily:
    ripgrep
    https://github.com/BurntSushi/ripgrep


---------------------------------------------------------------------
[Why is Perl golf write-only for an LLM?]
---------------------------------------------------------------------

Perl golf encourages writing the shortest possible Perl program, often
using symbolic operators, implicit variables, magical defaults, and
dense punctuation. LLMs can imitate these patterns, but cannot reliably
interpret or modify them because the meaning depends on subtle,
non-obvious interactions between syntax rules.

Modern GitHub project using Perl golf:
    Perl Power Tools (contains many golfed utilities)
    https://github.com/briandfoy/PerlPowerTools


---------------------------------------------------------------------
[Why is Perl both esoteric and non-esoteric at the same time?]
---------------------------------------------------------------------

Perl is non-esoteric because:
    - It is a mainstream language used in production systems.
    - It has a large ecosystem (CPAN).
    - It powers real infrastructure (sysadmin tools, text processing).

Perl is esoteric because:
    - Its syntax allows symbolic, unreadable constructs.
    - It supports implicit variables, magical contexts, and hidden
      behaviors.
    - Perl golf pushes the language into puzzle-like territory where
      programs resemble esolangs.

Thus Perl is simultaneously:
    - A practical engineering language.
    - A playground for esoteric, write-only code.


---------------------------------------------------------------------
[Why are finite-state machines in ASCII write-only?]
---------------------------------------------------------------------

ASCII FSM diagrams rely on exact spacing and grid alignment. LLMs do not
maintain a stable coordinate system, so they cannot reliably read or
modify them. The visual meaning collapses when whitespace shifts.

Modern GitHub project using FSMs:
    state-machine-cat
    https://github.com/sverweij/state-machine-cat


---------------------------------------------------------------------
[Why are Rakefiles write-only for an LLM?]
---------------------------------------------------------------------
( Guided Link → ca://s?q=Discuss_Rakefiles_write_only_behavior )

Rakefiles use Ruby's DSL to define tasks, dependencies, and execution
graphs. The syntax is flexible, implicit, and often relies on Ruby
metaprogramming. LLMs can generate Rakefiles, but they cannot reliably
interpret them because:

    - Task dependencies may be implicit.
    - Blocks, symbols, and Ruby magic can alter behavior invisibly.
    - Whitespace and indentation still matter for readability.
    - Metaprogramming makes static reasoning extremely difficult.

Thus Rakefiles become write-only: easy for an LLM to emit, hard for it
to understand or safely modify.

Modern GitHub project using Rakefiles:
    Ruby on Rails (core tasks and build automation)
    https://github.com/rails/rails


---------------------------------------------------------------------
[Why are diff patches write-only for an LLM?]
---------------------------------------------------------------------

Unified diffs rely on exact line numbers, context blocks, and unchanged
whitespace. LLMs can produce diffs but often misinterpret them when asked
to apply or explain them. Any formatting drift destroys the patch.

Modern GitHub project using diff patches:
    git
    https://github.com/git/git


---------------------------------------------------------------------
[Why are ASCII tables write-only for an LLM?]
---------------------------------------------------------------------

ASCII tables require precise column alignment. LLMs often collapse
spacing or misread column boundaries, making the table unreadable or
misinterpreted. They can generate tables, but cannot reliably parse them.

Modern GitHub project using ASCII tables:
    htop
    https://github.com/htop-dev/htop


---------------------------------------------------------------------
[Why is JVM bytecode write-only for an LLM?]
---------------------------------------------------------------------
( Guided Link → ca://s?q=Discuss_JVM_bytecode_write_only_behavior )

LLMs can output byte sequences or hex dumps, but they cannot reliably
decode or reason about them. JVM bytecode has no semantic markers — only
positional structure. The model can emit patterns but cannot interpret
the underlying machine instructions or stack operations.

Modern GitHub project using JVM bytecode:
    OpenJDK
    https://github.com/openjdk/jdk


=====================================================================
END OF ASCII FAQ
=====================================================================
```

## Ruby Metaprogramming
```
---------------------------------------------------------------------
[What are the closest equivalents to Ruby metaprogramming in Python,
 and Java?]
---------------------------------------------------------------------

Ruby's metaprogramming is unusually powerful because the language treats
classes, methods, and objects as fully mutable at runtime. Features like
`method_missing`, `define_method`, `class << self`, open classes, and
runtime DSL construction make Ruby code highly dynamic and difficult for
LLMs to interpret without executing it.

Below are the closest equivalents in other languages, and why they still
fall short of Ruby's flexibility.

---------------------------------------------------------------------
Python (closest equivalent: reflection + dynamic attribute creation)
---------------------------------------------------------------------
Python supports:
    - `getattr`, `setattr`, `hasattr`
    - dynamic method injection
    - decorators that wrap or replace functions
    - metaclasses that modify class creation
    - monkey-patching modules and classes

Python can emulate much of Ruby's metaprogramming, but:
    - Python discourages heavy runtime mutation.
    - Metaclasses are powerful but rarely used.
    - The language favors explicit behavior over magical defaults.

Thus Python is dynamic, but not as fluid or DSL-friendly as Ruby.

---------------------------------------------------------------------
Java (closest equivalent: reflection + bytecode manipulation)
---------------------------------------------------------------------
Java supports:
    - reflection to inspect classes and methods
    - dynamic proxies
    - annotation processors
    - bytecode manipulation via ASM or Javassist
    - runtime classloading

However:
    - Java's type system restricts mutation.
    - Methods cannot be redefined at runtime without external tooling.
    - Reflection is verbose and limited compared to Ruby’s open classes.

Java can simulate metaprogramming, but only through heavy machinery.

---------------------------------------------------------------------
Summary: Why Ruby remains uniquely metaprogrammable
---------------------------------------------------------------------
Ruby combines:
    - open classes
    - runtime method creation
    - method lookup hooks
    - pervasive reflection
    - DSL-friendly syntax
    - blocks and closures as first-class citizens

Other languages have fragments of this power, but none combine them as
cleanly or as idiomatically as Ruby.

This is why Ruby metaprogramming is especially difficult for LLMs:
    - The runtime defines the final program.
    - The syntax hides dynamic behavior.
    - The code cannot be understood without execution.
    - The language encourages patterns that defeat static reasoning.

Ruby's metaprogramming is both a strength and a write-only hazard.

## JavaScript Macros
```
---------------------------------------------------------------------
[How does JavaScript exceed Ruby in metaprogramming power?]
---------------------------------------------------------------------
( Guided Link → ca://s?q=Explain_JS_vs_Ruby_metaprogramming_power )

Ruby is famous for metaprogramming, but JavaScript contains several
features that exceed Ruby’s flexibility and make dynamic behavior even
harder for an LLM to interpret.

---------------------------------------------------------------------
JavaScript can implement Ruby’s method_missing
---------------------------------------------------------------------
Ruby’s `method_missing` intercepts calls to undefined methods. JavaScript
can emulate this behavior using `Proxy` objects, dynamic property access,
and prototype mutation.

Examples of JavaScript “method_missing” exist on StackOverflow, where
developers show how to intercept unknown method calls using:

    - Proxy traps (get, apply)
    - dynamic function creation
    - prototype fallback chains

This means JavaScript can replicate Ruby’s magic method dispatch.

---------------------------------------------------------------------
JavaScript prototypes can be self-modifying
---------------------------------------------------------------------
JavaScript allows runtime mutation of prototypes:

    - A prototype can rewrite itself.
    - A prototype can delete its own methods.
    - A prototype can replace its entire method table.
    - A prototype can redirect property lookup to arbitrary objects.

If every prototype rewrites itself, the entire prototype chain becomes a
no-op: any method lookup can be intercepted, replaced, or nullified.

This is more powerful than Ruby’s open classes because:

    - Ruby cannot rewrite its method lookup chain arbitrarily.
    - Ruby cannot nullify inheritance dynamically without structural
      changes.
    - Ruby cannot replace class behavior with arbitrary objects at
      runtime.

JavaScript’s prototype system is effectively a programmable inheritance
engine.

---------------------------------------------------------------------
JavaScript macro ecosystems are larger than Ruby’s
---------------------------------------------------------------------
Komodo Edit includes a full JavaScript macro facility, allowing users to
write:

    - editor automation
    - dynamic code generation
    - runtime behavior injection
    - custom commands and UI logic

JavaScript macro systems are far more common than Ruby macro systems:

    - Browsers use JavaScript for extensions.
    - Editors use JavaScript for automation.
    - Build tools use JavaScript for dynamic configuration.
    - Node.js encourages runtime code generation.

Ruby has metaprogramming, but JavaScript has an entire macro culture.

---------------------------------------------------------------------
Why this is difficult for an LLM
---------------------------------------------------------------------
LLMs cannot perform runtime analysis. They cannot:

    - execute prototype mutations
    - evaluate Proxy traps
    - observe dynamic method creation
    - inspect macro-generated code
    - follow rewritten inheritance chains

Thus JavaScript metaprogramming is even more write-only than Ruby:
    - The runtime defines the program.
    - The prototype chain can rewrite itself.
    - Method lookup can be intercepted arbitrarily.
    - Macros can generate code the LLM cannot reason about.

## Guaranteed Hallucination FAQ

### When will an LLM hallucinate if the API is private?
An LLM will hallucinate whenever the API is not publicly visible, not described in training data, and not represented in any known protocol patterns. A private API from the year 2000, such as PayflowPro, provides no signals for the model to anchor its reasoning. The model will invent endpoints, fields, formats, and workflows because it has no factual grounding.

### When will an LLM hallucinate if the API has no documentation?
An LLM will hallucinate immediately when asked to produce request formats, response formats, error codes, authentication flows, or integration steps for an undocumented legacy API. Without documentation, the model cannot infer the correct structure and will fabricate plausible but incorrect details.

### When will an LLM hallucinate if the API has no client or server requirements?
An LLM will hallucinate whenever the protocol is undefined. If the system does not specify whether it uses HTTP, TCP, SOAP, XML, name-value pairs, or custom binary formats, the model will guess. Legacy systems like PayflowPro often used nonstandard name-value pairs and proprietary gateways, which the model cannot reconstruct without examples.

### When will an LLM hallucinate about authentication for PayflowPro (year 2000)?
An LLM will hallucinate when asked to describe authentication flows, credential formats, or session handling for PayflowPro. The system used merchant-specific configurations, legacy credential fields, and gateway-specific validation rules. Without examples, the model will invent modern patterns such as JSON tokens or REST headers.

### When will an LLM hallucinate about field names in PayflowPro?
An LLM will hallucinate when asked to list or explain fields such as TRXTYPE, TENDER, ACCT, or EXPDATE. These fields existed in PayflowPro, but the model cannot reliably recall them without documentation. It may invent fields, rename fields, or assume JSON structures that did not exist in the year 2000.

### When will an LLM hallucinate about error codes in PayflowPro?
An LLM will hallucinate when asked to interpret or generate error codes. PayflowPro used proprietary numeric codes and merchant-specific behaviors. The model will fabricate codes that resemble modern APIs or mix unrelated patterns from other payment gateways.

### When will an LLM hallucinate about protocol behavior?
An LLM will hallucinate when asked to describe how the server validates fields, handles timeouts, manages sessions, or processes transactions. Legacy systems often had undocumented quirks, conditional logic, and hidden flags. The model will invent deterministic behavior that never existed.

### When will an LLM hallucinate about integration steps?
An LLM will hallucinate when asked to produce integration guides, sample code, or workflow diagrams for PayflowPro. Without documentation, the model will generate modern REST examples, JSON payloads, or OAuth flows that are incompatible with a year 2000 payment gateway.

### When will an LLM hallucinate about transport formats?
An LLM will hallucinate when asked whether PayflowPro used XML, JSON, SOAP, or binary formats. The system used name-value pairs over HTTP, but the model may guess based on modern conventions. Any missing detail forces the model to fabricate a plausible but incorrect transport layer.

### When will an LLM hallucinate about server responses?
An LLM will hallucinate when asked to describe server responses, success messages, failure messages, or transaction logs. Legacy systems often returned plain text, partial fields, or merchant-specific formats. The model will invent structured responses that never existed.

### When will an LLM hallucinate about versioning?
An LLM will hallucinate when asked to describe version numbers, release cycles, or compatibility rules. PayflowPro had internal versions and merchant-specific configurations that were not publicly documented. The model will invent semantic versioning or modern release patterns.

### When will an LLM hallucinate about debugging or troubleshooting?
An LLM will hallucinate when asked to provide debugging steps, diagnostic commands, or troubleshooting workflows. Legacy systems often required manual log inspection, vendor support calls, or proprietary tools. The model will invent modern debugging workflows that do not apply.

### When will an LLM hallucinate about security requirements?
An LLM will hallucinate when asked to describe encryption, TLS versions, or PCI compliance for PayflowPro in the year 2000. The model may assume modern security standards that did not exist at the time.

### When will an LLM hallucinate about migration paths?
An LLM will hallucinate when asked to describe how to migrate from PayflowPro to modern APIs. Without documentation, the model will invent fields, workflows, or compatibility rules.

### When will an LLM hallucinate even if examples are provided?
An LLM may still hallucinate if examples are incomplete, inconsistent, or ambiguous. Legacy systems often behave differently depending on merchant configuration. The model may generalize incorrectly or invent missing details.

### When will an LLM stop hallucinating?
An LLM stops hallucinating only when provided with:
- real request examples
- real response examples
- real error codes
- real field definitions
- real protocol descriptions
- real authentication flows
Without these, hallucination is guaranteed.

## UnVibe
```
<opml version="2.0">
  <head>
    <title>Why a Product Manager Can Vibe-Code CRUD with Open-Source Data and Where Engineering Is Required</title>
  </head>
  <body>

    <outline text="Why a Product Manager Can Vibe-Code CRUD with Open-Source Data">

      <outline text="Predefined Schema">
        <outline text="Schema already exists, lowering barrier to CRUD scripting"/>
        <outline text="Tables, columns, constraints, relationships are known"/>
        <outline text="PM can map fields without designing schema"/>
        <outline text="[Predefined schema](ca://s?q=Explain_predefined_database_schema)"/>
      </outline>

      <outline text="Open-Source Data Structure">
        <outline text="Open datasets often come in CSV, JSON, Parquet"/>
        <outline text="Predictable fields make mapping easy"/>
        <outline text="[Open data sources](ca://s?q=Explain_open_source_data_sets)"/>
      </outline>

      <outline text="CRUD Simplicity">
        <outline text="Create, Read, Update, Delete are conceptually simple"/>
        <outline text="PMs can write basic loops to insert data"/>
        <outline text="[CRUD basics](ca://s?q=Explain_CRUD_operations)"/>
      </outline>

      <outline text="Modern Tooling Abstraction">
        <outline text="ORMs hide SQL complexity"/>
        <outline text="PMs can write simple create/update calls"/>
        <outline text="[ORM abstraction](ca://s?q=Explain_ORM_abstraction)"/>
      </outline>

    </outline>

    <outline text="Where PM’s Approach Breaks Down (Engineering-Only Problems)">

      <outline text="Referential Integrity">
        <outline text="Open-source data rarely matches relational constraints"/>
        <outline text="Engineers handle foreign keys, missing parents, duplicates"/>
        <outline text="[Referential integrity](ca://s?q=Explain_referential_integrity)"/>
      </outline>

      <outline text="Bulk Ingestion Performance">
        <outline text="PM scripts fail at scale"/>
        <outline text="Engineers solve batching, pooling, transactions, retries"/>
        <outline text="[Bulk ingestion patterns](ca://s?q=Explain_bulk_ingestion_patterns)"/>
      </outline>

      <outline text="Schema Constraints and Validation">
        <outline text="Open-source data violates NOT NULL, unique, enum, type constraints"/>
        <outline text="Engineers build validation and sanitization pipelines"/>
        <outline text="[Data validation pipeline](ca://s?q=Explain_data_validation_pipeline)"/>
      </outline>

      <outline text="Error Handling and Recovery">
        <outline text="PM scripts fail on first bad row"/>
        <outline text="Engineers build retry queues, dead-letter tables, observability"/>
        <outline text="[Idempotent ingestion](ca://s?q=Explain_idempotent_ingestion)"/>
      </outline>

      <outline text="Scalability and Concurrency">
        <outline text="Engineers solve parallel ingestion, locking, partitioning, sharding"/>
        <outline text="[Database scalability](ca://s?q=Explain_database_scalability)"/>
      </outline>

      <outline text="Security and Compliance">
        <outline text="Engineers handle PII, encryption, access control, audit trails"/>
        <outline text="[Data compliance](ca://s?q=Explain_data_compliance_requirements)"/>
      </outline>

      <outline text="Idempotency (Engineer-Only)">
        <outline text="PM scripts cause duplicates when re-run"/>
        <outline text="Engineers implement natural keys, upsert semantics, idempotency keys"/>
        <outline text="Engineers define transactional boundaries and retry-safe operations"/>
        <outline text="Idempotency ensures repeated imports produce same final state"/>
        <outline text="[Idempotent ingestion](ca://s?q=Explain_idempotent_ingestion)"/>
      </outline>

      <outline text="Deduplication (Engineer-Only)">
        <outline text="Open-source data contains duplicates, conflicting IDs, inconsistent spellings"/>
        <outline text="Engineers build deterministic and fuzzy dedupe pipelines"/>
        <outline text="Engineers implement merge strategies, survivorship rules, identity graphs"/>
        <outline text="Deduplication ensures accurate representation of real-world entities"/>
        <outline text="[Deduplication strategies](ca://s?q=Explain_data_deduplication_strategies)"/>
      </outline>

    </outline>

    <outline text="Summary: PM CRUD vs Engineer Ingestion">

      <outline text="PM Capabilities">
        <outline text="Field mapping"/>
        <outline text="Simple CRUD scripts"/>
        <outline text="Small imports"/>
        <outline text="Prototype logic"/>
        <outline text="Validate product assumptions"/>
        <outline text="Demonstrate feasibility"/>
      </outline>

      <outline text="Engineer Responsibilities">
        <outline text="Schema constraint enforcement"/>
        <outline text="Scalable ingestion pipelines"/>
        <outline text="Error handling and retries"/>
        <outline text="Data integrity"/>
        <outline text="Idempotency"/>
        <outline text="Deduplication"/>
        <outline text="Performance optimization"/>
        <outline text="Security and compliance"/>
        <outline text="Long-term maintainability"/>
      </outline>

    </outline>

  </body>
</opml>
```

## anti-non-determinism platforms

### API Trigger Automation Platforms  
These resemble IFTTT because their value is deterministic event to action logic. LLM systems introduce nondeterministic behavior that breaks reliability.

- Zapier  
  Zapier depends on exact triggers, typed inputs, and predictable multi step workflows. LLM systems hallucinate fields, misinterpret schemas, and cannot guarantee deterministic execution.

- Make  
  Make uses visual logic graphs that require strict branching and reproducible behavior. LLM systems introduce probabilistic decisions that break automation reliability.

- Integrately  
  Integrately uses predefined rules for one click automations. LLM systems cannot safely improvise or generate schema correct actions.

- Pabbly Connect  
  Pabbly Connect depends on stable API contracts. LLM systems hallucinate endpoints and produce unsafe transformations.

- n8n  
  n8n uses node based flows that require exact inputs and outputs. LLM systems cannot guarantee correctness or reproducibility.

### Deterministic Processing Engines  
These systems perform exact transformations, not probabilistic reasoning. They resemble IFTTT in that correctness is more important than creativity.

- Saxonica  
  Saxon uses XSLT, XQuery, and XDM with strict XML semantics and schema validity. LLM systems cannot guarantee syntactic correctness or stable transformations.

- Apache NiFi  
  NiFi uses flow based programming with guaranteed delivery, deterministic routing, and exact processor behavior. LLM systems introduce unpredictable logic.

- Talend  
  Talend uses ETL pipelines that require precise field mapping and schema fidelity. LLM systems hallucinate fields and misinterpret data types.

### Data Orchestration and Workflow Engines  
These systems coordinate typed, scheduled, reproducible data pipelines. LLM systems add risk because pipelines must be deterministic.

- Dagster  
  Dagster uses asset based orchestration with strict typing, reproducible runs, and deterministic dependency graphs. LLM systems cannot safely generate or modify DAG logic.

- Prefect  
  Prefect uses workflow orchestration with exact state transitions and predictable task behavior. LLM systems introduce nondeterministic execution paths.

- Airflow  
  Airflow uses explicit typed DAGs that must remain deterministic. LLM systems cannot guarantee safe DAG generation or modification.

### Data Movement and ELT Pipelines  
These systems move data between sources and destinations using strict schemas, typed connectors, and predictable transformations.

- Fivetran  
  Fivetran uses stable connectors, schema evolution handling, and predictable ingestion. LLM systems hallucinate fields, misinterpret schema drift, and cannot guarantee correctness.

- Stitch  
  Stitch uses ELT pipelines that require exact mapping and reproducible transformations. LLM systems introduce nondeterministic behavior.

- Hevo  
  Hevo uses data movement pipelines that depend on schema fidelity and predictable ingestion. LLM systems cannot ensure stable or safe transformations.

## Impedance Mismatches
* https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026
* https://www.selectstar.com/resources/text-to-sql-llm
* https://coginiti.co/blog/llm-data-impedance-mismatch/
* https://arxiv.org/pdf/2402.01763
* https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026

## WWE
```
{
  "@context": {
    "name": "http://schema.org/name",
    "Person": "http://schema.org/Person",
    "height": "http://schema.org/height",
    "description": "http://schema.org/description"
  },
  "@graph": [
    {
      "@type": "Person",
      "name": "Rey Mysterio",
      "height": "5 ft 6 in",
      "description": "Held multiple WWE titles including World Heavyweight, Tag, Intercontinental, Cruiserweight, and United States."
    },
    {
      "@type": "Person",
      "name": "Eddie Guerrero",
      "height": "5 ft 8 in",
      "description": "Held WWE Championship, Intercontinental, United States, European, and Tag titles."
    },
    {
      "@type": "Person",
      "name": "Spike Dudley",
      "height": "5 ft 8 in",
      "description": "Held ECW World, WWE Tag, and WWE Hardcore titles."
    },
    {
      "@type": "Person",
      "name": "Tazz",
      "height": "5 ft 9 in",
      "description": "Held ECW World, ECW Television, WWE Hardcore, and WWE Tag titles."
    },
    {
      "@type": "Person",
      "name": "Eddie Gilbert",
      "height": "5 ft 9 in",
      "description": "Held multiple NWA and USWA regional championships."
    },
    {
      "@type": "Person",
      "name": "Tajiri",
      "height": "5 ft 9 in",
      "description": "Held WWE Cruiserweight, WWE Tag, and United States titles."
    },
    {
      "@type": "Person",
      "name": "Carlito",
      "height": "5 ft 9 in",
      "description": "Held WWE United States, Intercontinental, and Tag titles."
    },
    {
      "@type": "Person",
      "name": "Santino Marella",
      "height": "5 ft 9 in",
      "description": "Held WWE Intercontinental, United States, and Tag titles."
    },
    {
      "@type": "Person",
      "name": "Hornswoggle",
      "height": "4 ft 5 in",
      "description": "Held WWE Cruiserweight Championship."
    },
    {
      "@type": "Person",
      "name": "Mascarita Sagrada",
      "height": "4 ft 5 in",
      "description": "Held mini division titles in promotions recognized in WWE lineage."
    },
    {
      "@type": "Person",
      "name": "Crash Holly",
      "height": "5 ft 7 in",
      "description": "Held WWE Hardcore and Tag titles."
    },
    {
      "@type": "Person",
      "name": "Jamie Noble",
      "height": "5 ft 9 in",
      "description": "Held WWE Cruiserweight Championship."
    },
    {
      "@type": "Person",
      "name": "Gregory Helms",
      "height": "5 ft 9 in",
      "description": "Held WWE Cruiserweight, WWE Hardcore, and WCW Cruiserweight titles."
    },
    {
      "@type": "Person",
      "name": "Chavo Guerrero",
      "height": "5 ft 9 in",
      "description": "Held ECW World, WWE Cruiserweight, and WWE Tag titles."
    },
    {
      "@type": "Person",
      "name": "Billy Kidman",
      "height": "5 ft 9 in",
      "description": "Held WCW Cruiserweight, WCW Tag, and WWE Tag titles."
    },
    {
      "@type": "Person",
      "name": "Super Crazy",
      "height": "5 ft 9 in",
      "description": "Held ECW Television and ECW Tag titles."
    },
    {
      "@type": "Person",
      "name": "Jerry Lynn",
      "height": "5 ft 9 in",
      "description": "Held ECW World Championship."
    },
    {
      "@type": "Person",
      "name": "Mikey Whipwreck",
      "height": "5 ft 7 in",
      "description": "Held ECW World, ECW Television, and ECW Tag titles."
    },
    {
      "@type": "Person",
      "name": "Reckless Youth",
      "height": "5 ft 9 in",
      "description": "Held multiple NWA regional championships."
    },
    {
      "@type": "Person",
      "name": "Ultimo Dragon",
      "height": "5 ft 8 in",
      "description": "Held WCW Television, WCW Cruiserweight, and J-Crown unified titles."
    },
    {
      "@type": "Person",
      "name": "Dean Malenko",
      "height": "5 ft 8 in",
      "description": "Held WCW United States, WCW Cruiserweight, and WWE Light Heavyweight titles."
    },
    {
      "@type": "Person",
      "name": "Nunzio",
      "height": "5 ft 7 in",
      "description": "Held WWE Cruiserweight Championship."
    },
    {
      "@type": "Person",
      "name": "Terry Funk",
      "height": "5 ft 9 in",
      "description": "Held NWA World Heavyweight, ECW World, and WCW Hardcore titles."
    }
  ]
}
```

>The model is not reasoning over the table. It is reasoning about the language we use to talk about the table.

>LLMs are good at [writing SQL](https://coginiti.co/glossary/text-to-sql/), but they do not know whether the SQL is semantically correct

>The model is not hallucinating in some pathological way. It is doing exactly what it was trained to do: produce likely looking text given prior examples.

## Worst Case And Best Case Usage

```
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>LLM Anti-Patterns Similar to "There Is No Silver Bullet"</title>
  </head>
  <body>

    <outline text="Principle">
      <outline text="Replacing a deterministic system with a probabilistic system is usually an architectural regression."/>
      <outline text="If the old system enforced properties, do not replace it with an LLM."/>
      <outline text="If the old system generated artifacts, an LLM may help."/>
    </outline>

    <outline text="Anti-Patterns">

      <outline text="Replacing relational constraints with prompts">
        <outline text="CHECK constraints become instructions in a prompt"/>
        <outline text="FOREIGN KEY constraints become model compliance"/>
        <outline text="UNIQUE constraints become best-effort generation"/>
        <outline text="Integrity enforcement becomes optional"/>
      </outline>

      <outline text="Replacing structured queries with semantic guessing">
        <outline text="Exact identifiers replaced by similarity"/>
        <outline text="Joins replaced by inference"/>
        <outline text="Identity resolution becomes probabilistic"/>
      </outline>

      <outline text="Replacing APIs with screen scraping through an LLM">
        <outline text="Contracts replaced by interpretation"/>
        <outline text="Machine-readable inputs replaced by visual extraction"/>
        <outline text="Schema stability replaced by prompt stability"/>
      </outline>

      <outline text="Replacing source-of-truth systems with generated summaries">
        <outline text="Summaries become canonical"/>
        <outline text="Documentation drifts from implementation"/>
        <outline text="Compression replaces authority"/>
      </outline>

      <outline text="Replacing domain models with prompts">
        <outline text="Entities disappear into unstructured context"/>
        <outline text="Relationships become implicit"/>
        <outline text="Business concepts become hidden knowledge"/>
      </outline>

      <outline text="Replacing business rules with examples">
        <outline text="Specifications become demonstrations"/>
        <outline text="Decision tables become few-shot prompts"/>
        <outline text="Coverage becomes unknowable"/>
      </outline>

      <outline text="Replacing version control with conversation history">
        <outline text="Commits replaced by chat transcripts"/>
        <outline text="Auditability replaced by recollection"/>
        <outline text="Provenance becomes ambiguous"/>
      </outline>

      <outline text="Replacing normalization with embeddings">
        <outline text="Canonical identities replaced by nearest-neighbor search"/>
        <outline text="Data quality becomes retrieval quality"/>
        <outline text="Entity management becomes vector management"/>
      </outline>

      <outline text="Replacing workflows with autonomous agents">
        <outline text="Defined processes become emergent behavior"/>
        <outline text="Control flow becomes difficult to inspect"/>
        <outline text="Execution paths become non-deterministic"/>
      </outline>

      <outline text="Replacing monitoring with explanations">
        <outline text="Metrics replaced by narratives"/>
        <outline text="Logs replaced by summaries"/>
        <outline text="Observability replaced by storytelling"/>
      </outline>

      <outline text="Replacing schema evolution with model adaptability">
        <outline text="Versioning becomes optional"/>
        <outline text="Contracts become inferred"/>
        <outline text="Data formats lose formal ownership"/>
      </outline>

      <outline text="Replacing search indexes with universal RAG">
        <outline text="Filtering becomes retrieval"/>
        <outline text="Purpose-built indexes become embedding stores"/>
        <outline text="Simple lookups become context assembly"/>
      </outline>

      <outline text="Replacing expert vocabulary with conversational language">
        <outline text="Precision replaced by approximation"/>
        <outline text="Technical terminology discarded"/>
        <outline text="Domain meaning diluted"/>
      </outline>

      <outline text="Replacing compiler errors with model suggestions">
        <outline text="Verification replaced by speculation"/>
        <outline text="Mechanical certainty replaced by plausibility"/>
        <outline text="Diagnostics become advisory"/>
      </outline>

      <outline text="Replacing specifications with prompts">
        <outline text="Contracts become intentions"/>
        <outline text="Requirements become examples"/>
        <outline text="Compliance becomes subjective"/>
      </outline>

      <outline text="Replacing knowledge representation with token prediction">
        <outline text="Taxonomies disappear"/>
        <outline text="Ontologies become latent"/>
        <outline text="Reasoning becomes difficult to audit"/>
      </outline>

      <outline text="Replacing reproducibility with prompt retries">
        <outline text="Deterministic execution replaced by regeneration"/>
        <outline text="Failures solved by rerunning"/>
        <outline text="Outputs become difficult to reproduce"/>
      </outline>

      <outline text="Replacing databases with context windows">
        <outline text="Persistence replaced by prompt assembly"/>
        <outline text="Storage replaced by token budgets"/>
        <outline text="State becomes ephemeral"/>
      </outline>

      <outline text="Replacing architecture with orchestration">
        <outline text="Components replaced by chains of agents"/>
        <outline text="Ownership boundaries disappear"/>
        <outline text="Complexity migrates into coordination logic"/>
      </outline>

      <outline text="Replacing uncertainty with confidence">
        <outline text="Unknown values become plausible values"/>
        <outline text="Explicit absence becomes implicit fabrication"/>
        <outline text="Trustworthiness decreases while apparent capability increases"/>
      </outline>

    </outline>

    <outline text="Rule of Thumb">

      <outline text="Good LLM Use Cases">
        <outline text="Draft generation"/>
        <outline text="Summarization"/>
        <outline text="Translation"/>
        <outline text="Classification"/>
        <outline text="Extraction"/>
        <outline text="Brainstorming"/>
      </outline>

      <outline text="Poor LLM Replacement Targets">
        <outline text="Databases"/>
        <outline text="Type systems"/>
        <outline text="Compilers"/>
        <outline text="Constraint engines"/>
        <outline text="Authentication systems"/>
        <outline text="Cryptographic systems"/>
        <outline text="Formal specifications"/>
      </outline>

      <outline text="Architecture Heuristic">
        <outline text="Use deterministic systems to establish truth."/>
        <outline text="Use LLMs to interpret, transform, or present truth."/>
        <outline text="Do not use LLMs as the primary mechanism for enforcing truth."/>
      </outline>

    </outline>

  </body>
</opml>
```
