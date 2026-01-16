>Any reference to an array of tables points to the most recently defined table element

>URLs for the Model, URITemplates for the View, URITemplate Parser for the Controller

>Simplified stylesheets therefore cannot use [template rules](https://www.w3.org/TR/xslt-30/#dt-template-rule), [global variables](https://www.w3.org/TR/xslt-30/#dt-global-variable), [stylesheet parameters](https://www.w3.org/TR/xslt-30/#dt-stylesheet-parameter), [stylesheet functions](https://www.w3.org/TR/xslt-30/#dt-stylesheet-function), [keys](https://www.w3.org/TR/xslt-30/#dt-key), [attribute-sets](https://www.w3.org/TR/xslt-30/#dt-attribute-set), or [output definitions](https://www.w3.org/TR/xslt-30/#dt-output-definition). In turn this means that the only useful way to initiate the transformation is to supply a document node as the [initial match selection](https://www.w3.org/TR/xslt-30/#dt-initial-match-selection)

## For Non-Coders
* front-end: POST to an iframe
* middleware: [POST to a stylesheet](https://stackoverflow.com/questions/4252021/ajax-xsl-using-post-parameters-in-xslt/23555349#23555349)
* back-end: POST by email
* full stack: simplified stylesheets

## Simplified Stylesheet
```
<?xml version="1.0" encoding="UTF-8"?>
 <section
  xsl:version="1.0"
  xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
  xmlns=""
 >

    <blockquote>
        <xsl:for-each select="document('movies.xml')//processing-instruction()[contains(., '2014')]">
            <p><xsl:value-of select="concat( local-name(),' ', current() )"/></p>

            <a href="{substring-before(document('movies.xml')//processing-instruction(),',')}">
                <input type="button" value="Stream {local-name()}"/>
            </a>

            <a href="{substring-after(document('movies.xml')//processing-instruction(),',')}">
                <input type="button" value="{local-name()} Soundtrack"/>                    
            </a>

        </xsl:for-each>            
    </blockquote>

 </section>
```

Then include it:

```
<stylesheet version="1.0" xmlns="http://www.w3.org/1999/XSL/Transform">
    <include href="simple.xsl"/>
    <attribute-set name="foo"></attribute-set>
    <apply-templates/>
</stylesheet>
```

### Variables
| Format        | Mechanism / Style             | Example (`bar` defers to `foo`)                                             | Popularity ⚡ |
|---------------|-------------------------------|------------------------------------------------------------------------------|---------------|
| **XML**       | Native processing instruction | `<?foo enabled?> <?bar use="foo"?>`                               | ⭐⭐⭐⭐         |
| **YAML**      | Anchors + aliases             | `foo: &foo_ref true bar: *foo_ref`                                 | ⭐⭐⭐⭐         |
| **TOML**      | Namespaced keys               | `[foo] enabled = true [bar] depends_on = "foo"`                    | ⭐⭐⭐          |
| **Markdown**  | HTML comments or extensions   | `<!-- foo: enabled --> <!-- bar: depends on foo -->`               | ⭐⭐⭐⭐⭐        |
| **S-Expr**    | Symbolic forms                | `(define foo true) (define bar foo)`                               | ⭐⭐⭐⭐         |
| **ASN.1**     | Tagged types + sequence refs  | `Foo ::= BOOLEAN Bar ::= SEQUENCE { uses Foo }`                    | ⭐⭐           |
| **INI**       | Prefixed keys                 | `[foo] enabled=true [bar] depends=foo.enabled`                      | ⭐⭐⭐⭐         |
| **Dotfiles**  | Shell assignments & variables | `foo=enabled bar=$foo`                                              | ⭐⭐⭐⭐⭐        |

## LaTEX CALS Tables
* https://github.com/jgm/pandoc/issues/890

## Transclusion
* https://docs.oracle.com/en/applications/jd-edwards/interoperability/9.2.x/eotin/id-idref-support.html
* https://talk.tiddlywiki.org/t/transclusion-is-a-mystery-just-trying-to-show-content/10213
* https://groktiddlywiki.com/static/Filters%2520and%2520Transclusions.html
* https://dev.realworldocaml.org/data-serialization.html
* https://docbook.org/docs/transclusion/transclusion
* https://norman.walsh.name/2011/10/03/transclusion

## Lazy Loading
### React
```
/**
 * 📘 JSX-based Lazy Template Caching in React 17+
 * This version expands the original `$templateCache`-inspired pattern to support lazy-loading.
 * AngularJS uses `$templateRequest` or `ng-include` for async HTML loading.
 * React can accomplish similar behavior using `React.lazy` and dynamic `import()` calls.
 */

import React, { useState, useEffect, Suspense } from 'react';
import ReactDOM from 'react-dom';

// ===========================
// 🏗️ Step 1: Define the template cache (with support for lazy components)
// Allows storing both eager and lazy-loaded components by key
// ===========================

const templateCache = new Map();

const setTemplate = (key, loader) => {
  templateCache.set(key, loader);
};

const getTemplate = (key) => {
  return templateCache.get(key);
};

// ===========================
// 📦 Step 2: Register lazy template loaders
// Each template is registered with a dynamic `import()` loader.
// ===========================

setTemplate('welcome', () => import('./templates/WelcomeTemplate'));
setTemplate('goodbye', () => import('./templates/GoodbyeTemplate'));

// ===========================
// 🖼️ Step 3: TemplateHost dynamically loads and renders a component
// Uses React.lazy to enable on-demand loading from cache
// ===========================

const TemplateHost = ({ templateKey }) => {
  const [LazyComponent, setLazyComponent] = useState(null);

  useEffect(() => {
    const loader = getTemplate(templateKey);
    if (loader) {
      const Lazy = React.lazy(loader);
      setLazyComponent(() => Lazy);
    } else {
      setLazyComponent(null);
    }
  }, [templateKey]);

  return (
    <Suspense fallback={<p>Loading template...</p>}>
      {LazyComponent ? <LazyComponent /> : <p>No template found for key: {templateKey}</p>}
    </Suspense>
  );
};

// ===========================
// 🧪 Step 4: App component with template switching
// Demonstrates lazy-loading behavior interactively
// ===========================

const App = () => {
  const [activeTemplate, setActiveTemplate] = useState('welcome');

  return (
    <main>
      <h2>Lazy Template Switcher</h2>
      <button onClick={() => setActiveTemplate('welcome')}>Show Welcome</button>
      <button onClick={() => setActiveTemplate('goodbye')}>Show Goodbye</button>

      <div style={{ marginTop: '2rem' }}>
        <TemplateHost templateKey={activeTemplate} />
      </div>
    </main>
  );
};

// ===========================
// 🚪 Step 5: Bootstrap application
// In AngularJS, this step might parallel route-based lazy template retrieval.
// ===========================

ReactDOM.render(<App />, document.getElementById('root'));
```

### Vue 3
```
<!--
📘 Vue 3 Template Caching Inspired by AngularJS `$templateCache`

In AngularJS, `$templateCache.put('key', 'HTML string')` allows preloading and dynamic reuse of templates.
This Vue 3 adaptation simulates similar behavior using `defineAsyncComponent`, dynamic imports, and reactive caching.
-->

<script setup>
import { defineAsyncComponent, ref, h } from 'vue';

// ===========================
// 🏗️ Step 1: Define the template cache
// A reactive Map stores loader functions keyed by template name.
// This mimics $templateCache.put() and .get() in AngularJS.
// ===========================

const templateCache = new Map();

/**
 * Associates a key with an async loader function.
 * @param {string} key
 * @param {Function} loader
 */
function setTemplate(key, loader) {
  templateCache.set(key, loader);
}

/**
 * Retrieves an async loader function by key.
 * @param {string} key
 * @returns {Function | undefined}
 */
function getTemplate(key) {
  return templateCache.get(key);
}

// ===========================
// 📦 Step 2: Register async components
// Each template is registered with defineAsyncComponent and dynamic import.
// This replicates Angular’s `$templateRequest` or route-based template lazy-loading.
// ===========================

setTemplate('welcome', () =>
  defineAsyncComponent(() => import('./templates/WelcomeTemplate.vue'))
);

setTemplate('goodbye', () =>
  defineAsyncComponent(() => import('./templates/GoodbyeTemplate.vue'))
);

// ===========================
// 🖼️ Step 3: TemplateHost component
// Dynamically renders a component from cache using its key.
// This simulates AngularJS's `ng-include` using Vue's h() runtime renderer.
// ===========================

const activeTemplateKey = ref('welcome');
const ActiveComponent = ref(null);

watch(
  activeTemplateKey,
  async (key) => {
    const loader = getTemplate(key);
    ActiveComponent.value = loader ? await loader() : null;
  },
  { immediate: true }
);

// ===========================
// 🧪 Step 4: App template for switching templates
// Demonstrates dynamic lazy-loading and rendering behavior.
// AngularJS would typically use controllers and ng-include logic.
// ===========================
</script>

<template>
  <main>
    <h2>Lazy Template Switcher (Vue 3)</h2>
    <div style="margin-bottom: 1rem;">
      <button @click="activeTemplateKey = 'welcome'">Show Welcome</button>
      <button @click="activeTemplateKey = 'goodbye'">Show Goodbye</button>
    </div>

    <Suspense>
      <template #default>
        <component :is="ActiveComponent" />
      </template>
      <template #fallback>
        <p>Loading template...</p>
      </template>
    </Suspense>
  </main>
</template>
```

### Vue 2
```
<!--
📘 Vue 2 Template Caching Inspired by AngularJS `$templateCache`

In AngularJS, `$templateCache.put('key', 'HTML string')` enables template reuse and dynamic inclusion.
This Vue 2 adaptation mirrors that by dynamically loading and caching components using `Vue.component` and manual async handling.
-->

<template>
  <div>
    <h2>Lazy Template Switcher (Vue 2)</h2>
    <div style="margin-bottom: 1rem;">
      <button @click="switchTemplate('welcome')">Show Welcome</button>
      <button @click="switchTemplate('goodbye')">Show Goodbye</button>
    </div>

    <component :is="activeComponent" />
  </div>
</template>

<script>
// ===========================
// 🏗️ Step 1: Define template cache
// In Vue 2, we simulate $templateCache using a simple object to store component definitions.
// ===========================
const templateCache = {};

/**
 * Registers a lazy-loaded component by key.
 * @param {string} key
 * @param {Function} loader - returns a Promise resolving to a component
 */
function setTemplate(key, loader) {
  templateCache[key] = loader;
}

/**
 * Retrieves a component loader function by key.
 * @param {string} key
 * @returns {Function}
 */
function getTemplate(key) {
  return templateCache[key];
}

// ===========================
// 📦 Step 2: Preload lazy templates
// Each loader returns a Promise for a Vue component.
// Similar to AngularJS `$templateRequest()` but for Vue SFCs
// ===========================
setTemplate('welcome', () => import('./templates/WelcomeTemplate.vue'));
setTemplate('goodbye', () => import('./templates/GoodbyeTemplate.vue'));

export default {
  name: 'App',

  data() {
    return {
      activeComponent: {
        render: h => h('div', 'Loading...')
      }
    };
  },

  methods: {
    // ===========================
    // 🚪 Step 3: Load and switch templates on demand
    // Manually resolves the loader and updates `activeComponent`
    // Similar to `ng-include` controlled by a scope variable
    // ===========================
    async switchTemplate(key) {
      const loader = getTemplate(key);

      if (loader) {
        const componentModule = await loader();
        this.activeComponent = componentModule.default || componentModule;
      } else {
        this.activeComponent = {
          render: h => h('div', `No template found for key: ${key}`)
        };
      }
    }
  },

  // ===========================
  // 🧪 Step 4: Initialize default template
  // Automatically load one template on mount
  // Equivalent to AngularJS controller's default view logic
  // ===========================
  mounted() {
    this.switchTemplate('welcome');
  }
};
</script>
```

## Apache Velocity
* https://reintech.io/blog/java-code-generation-automatically-generating-java-code-from-templates
* https://cwiki.apache.org/confluence/display/velocity/PoweredByVelocity

## Card Metaphors
```
<svg width="400" height="200" viewBox="0 0 400 200" xmlns="http://www.w3.org/2000/svg">
  <!-- Left half with primary color -->
  <rect x="0" y="0" width="200" height="200" fill="#3498db"/>
  
  <!-- Right half with contrasting color -->
  <rect x="200" y="0" width="200" height="200" fill="#e74c3c"/>
  
  <!-- Image placeholder on the left side -->
  <circle cx="100" cy="100" r="60" fill="white" stroke="black" stroke-width="2"/>

  <!-- Contact information on the right side -->
  <text x="220" y="80" font-family="Arial" font-size="18" fill="white">John Doe</text>
  <text x="220" y="110" font-family="Arial" font-size="14" fill="white">john.doe@email.com</text>
  <text x="220" y="140" font-family="Arial" font-size="14" fill="white">+1 234 567 8901</text>
</svg>
```

## Don't Repeat Yourself (DRY)
### TOML
```
[shared]
db = { host = "localhost", port = 5432 }

[database]
host = shared.db.host
port = shared.db.port
```
### XML
```
<!DOCTYPE config [
  <!ENTITY db_host "localhost">
  <!ENTITY db_port "5432">
]>
<config>
  <database>
    <host>&db_host;</host>
    <port>&db_port;</port>
  </database>
</config>
```

### YAML
```
shared:
  db: &db_shared
    host: "localhost"
    port: 5432

database:
  <<: *db_shared
```

### INI
```
[DEFAULT]
host = localhost
port = 5432

[database]
host = %(host)s
port = %(port)s
```
## Minilanguages
| Instruction Set Variant | GitHub Repository URL                                   | Last README.md Update |
|--------------------------|--------------------------------------------------------|------------------------|
| RISC-V                  | [riscv/sail-riscv](https://github.com/riscv/sail-riscv) | March 26, 2024         |
| AluVM                   | [AluVM/aluvm-spec](https://github.com/AluVM/aluvm-spec) | February 17, 2024      |
| XSLT                    | [w3c/qtspecs](https://github.com/w3c/qtspecs)           | March 22, 2024         |
| AWK                     | [onetrueawk/awk](https://github.com/onetrueawk/awk)     | June 5, 2024           |
| M4                      | [autotools-mirror/m4](https://github.com/autotools-mirror/m4) | January 12, 2024       |
| SED                     | [onetrueawk/sed](https://github.com/onetrueawk/sed)     | April 15, 2024         |
| Tcl/Expect              | [aeruder/expect](https://github.com/aeruder/expect)     | August 16, 2022        |

## PItarget
### MSBuild Processing Instructions Metadata Details

The following tables outline metadata keys supported by the two custom processing instructions in MSBuild (`<?job ...?>` and `<?assembly ...?>`) along with descriptions and examples of their acceptable values.

---

## Processing Instruction: `<?job ...?>`

| **Metadata Key** | **Description**                                          | **Possible Values**                                                  |
|------------------|----------------------------------------------------------|----------------------------------------------------------------------|
| `id`             | Unique identifier for the build job                      | Any non-empty string (e.g., "job-001", "build-123")                   |
| `target`         | Specifies the build target to execute                    | e.g., "Build", "Clean", "Rebuild"                                     |
| `configuration`  | Build configuration setting                              | e.g., "Debug", "Release", "CustomConfig"                              |
| `platform`       | Target platform specification (CPU architecture)         | e.g., "AnyCPU", "x86", "x64"                                            |
| `priority`       | Execution priority level of the job                      | e.g., "High", "Normal", "Low" or numeric values (e.g., "1", "2", "3")   |

### Subtables for `<?job ...?>` Metadata Keys

#### For Key `id`
| **Key** | **Example Value**        |
|---------|--------------------------|
| id      | "job-001"                |

#### For Key `target`
| **Key**  | **Example Value** |
|----------|-------------------|
| target   | "Build"           |

#### For Key `configuration`
| **Key**       | **Example Value** |
|---------------|-------------------|
| configuration | "Release"         |

#### For Key `platform`
| **Key**   | **Example Value**  |
|-----------|--------------------|
| platform  | "x64"              |

#### For Key `priority`
| **Key**    | **Example Value** |
|------------|-------------------|
| priority   | "High"            |

---

## Processing Instruction: `<?assembly ...?>`

| **Metadata Key**  | **Description**                                                    | **Possible Values**                                                       |
|-------------------|--------------------------------------------------------------------|---------------------------------------------------------------------------|
| `path`            | File path to the assembly being referenced                         | Valid file path strings (e.g., "libs/MyAssembly.dll", "./bin/Release/MyLib.dll") |
| `version`         | Version of the referenced assembly                                 | Versions formatted as "major.minor.build.revision" (e.g., "1.0.0.0")         |
| `culture`         | Culture information for the assembly                               | e.g., "neutral", "en-US", "fr-FR"                                           |
| `publicKeyToken`  | Public key token used to strongly name the assembly                | Hexadecimal string (e.g., "b77a5c561934e089")                              |

### Subtables for `<?assembly ...?>` Metadata Keys

#### For Key `path`
| **Key** | **Example Value**                |
|---------|----------------------------------|
| path    | "libs/MyAssembly.dll"            |

#### For Key `version`
| **Key**  | **Example Value** |
|----------|-------------------|
| version  | "1.0.0.0"         |

#### For Key `culture`
| **Key**   | **Example Value** |
|-----------|-------------------|
| culture   | "neutral"         |

#### For Key `publicKeyToken`
| **Key**         | **Example Value**          |
|-----------------|----------------------------|
| publicKeyToken  | "b77a5c561934e089"         |


## Markup
The [W3 Word Processor Filters page](http://www.w3.org/Tools/Word_proc_filters.html) should answer most of these questions. For more details, here some resources on the evolution of separating content from presentation:

 * [Groff Mission Statement (pdf)](http://www.gnu.org/software/groff/groff-mission-statement.pdf)
 * [BBCode Guide](https://www.bbcode.org/how-to-use-bbcode-a-complete-guide.php)
 * [The Roots of SGML -- A Personal Recollection](http://www.sgmlsource.com/history/roots.htm)
 * [Java FAQ](http://www.cafeaulait.org/javafaq.html)
 * [Charles Goldfarb — the Godfather of Markup Languages](http://history-computer.com/Internet/Birth/Goldfarb.html)
 * [Markup Language Family Tree](http://www.jkemp.net/blog/2011/04/)
 * [Typesetting with Linux](http://www.antipope.org/charlie/old/linux/shopper/159.typesetting.html)
 * [A Triumph of Simplicity: James Clark on Markup Languages and XML](http://www.drdobbs.com/a-triumph-of-simplicity-james-clark-on-m/184404686)
 * [Markup and Style: History and Philosophy](http://www.cs.sfu.ca/~cameron/Teaching/470/markup1.html)
 * [Catalog of compilers, interpreters, and other language tools](http://www.faqs.org/faqs/compilers/free/part5/)
 * [Understanding the Taxonomy of Languages: Chapter 8 - Minilanguages](http://www.catb.org/esr/writings/taoup/html/ch08s01.html)
 * [SGML: In Memory of William W. Tunnicliffe](http://xml.coverpages.org/tunnicliffe.html)
 * [A Companion to Digital Humanities: Allen H. Renear - Text Encoding](http://www.digitalhumanities.org/companion/view?docId=blackwell/9781405103213/9781405103213.xml&chunk.id=ss1-3-5)
 * [Drawing inferences on the basis of markup](http://conferences.idealliance.org/extreme/html/2002/CMSMcQ01/EML2002CMSMcQ01.html)
 * [Rabbit/duck grammars: a validation method for overlapping structures](http://conferences.idealliance.org/extreme/html/2006/SperbergMcQueen01/EML2006SperbergMcQueen01.html)
 * [Markup Languages and (Non-) Hierarchies](http://xml.coverpages.org/hierarchies.html)
* https://varnish-cache.org/docs/3.0/tutorial/esi.html
* https://symfony.com/doc/current/http_cache/esi.html
* https://www.fastly.com/blog/using-esi-part-1-simple-edge-side-include/
* https://www.w3.org/TR/esi-invp
* https://nanojsx.io/
* https://www.w3.org/TR/edge-arch/
* https://www.npmjs.com/package/xmlpug
* https://www.npmjs.com/package/json-transforms
* https://jsonlogic.com/
* https://www.balisage.net/Proceedings/vol19/html/Lumley01/BalisageVol19-Lumley01.html
* http://www.saxonica.com/papers/xmlprague-2018mhk.pdf
* https://doc-snapshots.qt.io/qtivi/template-syntax.html
* https://shripadk.github.io/react/docs/jsx-gotchas.html
* http://blog.vjeux.com/2013/javascript/jsx-e4x-the-good-parts.html
* https://css-tricks.com/render-children-in-react-using-fragment-or-array-components/
* https://github.com/facebook/react/issues/11845
* https://github.com/vuejs/vue/issues/3832
* https://stackoverflow.com/questions/30852751/expected-corresponding-jsx-closing-tag-for-input-reactjs
* https://stackoverflow.com/questions/26354600/how-do-you-make-react-js-output-valid-xml-instead-of-html
* [AtomPub vs CMIS](https://www.oasis-open.org/committees/download.php/30907/CMIS%20--%20REST%20and%20HTTP%20--%20Dave%20N%20--%201-27-2009.pdf)
* [Freemarker vs Velocity](http://deepak-keswani.blogspot.com/2011/09/freemarker-vs-velocity-ftl-vs-vm.html)
* [OpenCms Documentation | Multilingual websites](https://documentation.opencms.org/opencms-documentation/localization/multilingual-websites/)

Markup and typesetting languages are the earliest examples of templating. Here is the Wikipedia definition:
>A markup language is a modern system for annotating a document in a way that is syntactically distinguishable from the text. The idea and terminology evolved from the "marking up" of manuscripts, i.e., the revision instructions by editors, traditionally written with a blue pencil on authors' manuscripts. Examples are typesetting instructions such as those found in troff and LaTeX, or structural markers such as XML tags.

Here is a diagram:
<pre>
                        RUNOFF                      "Generic Coding"                 "Editorial Structure Tags"
                   (Jerome Saltzer, 1964)         (William Tunnicliffe, 1967)          (Stanley Rice, pre-1970)
                            |                               |                                     |
                            |                               |                                     |
        TeX          roff - nroff - troff                   |-------------------------------------|
 (Don Knuth, 1977)   (Josef Osanna, 1973)                   |
                                                           GML
                                                    (Charles Goldfarb, 1969)
                                                            |                       SCRIBE
                                                            |                   (Brian Reid, 1980)
                                                            |                          |
                                                            |--------------------------|
                                                          SGML
                                                      (Standard, 1980)
                                                     |                |
                                                     |                |
                                                   HTML              XML
                                            (Berners-Lee, 1990)    (Standard, 1998)
</pre>
As far as web site templating, [SSI](http://www.webreference.com/programming/ssi/index.html) is the mother of them all.


From a security standpoint, JSP scriptlets have vulnerabilities:

>There are a handful of objects made available in JSPs which are susceptible to security flaws. Their corresponding Java class functions are used as is in scriptlets. All the same security rules should apply.
 
For example, one session variable:

     <%=session.getAttribute(name)%>

can taint another:

    <% 
    String name = request.getParameter("username");
    session.setAttribute("taintedAttribute", name);
    %>

and unescaped strings can be dangerous as well:

    <style>
    <%
      String parm = request.getParameter("foobar");
      String cssEscaped = Escape.cssString(parm);
    %>

    a[href *= "<%= cssEscaped %>"] {
       background-color: pink!important;
    }
    </style>
  
## XSLT 

### Canonical Example
* Repeat args, do not redefine vars
* Comment judiciously to avoid write-only code
* Use unconditional output to map input to output

```
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
    <xsl:output method="xml" indent="yes"/>

    <!-- Template to handle the default case when there's no 'data' element -->
    <xsl:template match="/">
        <results>
            <xsl:call-template name="myfunc">
                <xsl:with-param name="results" select="/results"/>
            </xsl:call-template>
        </results>
    </xsl:template>

    <!-- Template to simulate the 'myfunc' function -->
    <xsl:template name="myfunc">
        <xsl:param name="results"/>
        <xsl:variable name="foo">
            <xsl:choose>
                <xsl:when test="$results/data">
                    <xsl:copy-of select="$results/data"/>
                </xsl:when>
                <xsl:otherwise>
                    <?echo 'Failed to get results for: '; ?>
                    <?echo $results; ?>
                </xsl:otherwise>
            </xsl:choose>
        </xsl:variable>
        <foo>
            <xsl:choose>
                <xsl:when test="$foo">
                    <xsl:copy-of select="$foo"/>
                </xsl:when>
                <xsl:otherwise>
                    <?echo 'false' ?>
                </xsl:otherwise>
            </xsl:choose>
        </foo>
    </xsl:template>
</xsl:stylesheet>
```

## Processing Model
XSLT uses a hierarchy to allow parameters to be redefined:
* the `with-param` value has the highest precedence
* the `param` value has the second highest precedence
* the `value-of` value has the third highest precedence

For example:

    <xsl:template match="/">
        <xsl:call-template name="blob">
            <xsl:with-param name="par" select="'some-value'"/>
        </xsl:call-template>
    </xsl:template>
    
    <xsl:template name="blob">
        <xsl:param name="par" select="'default-value'"/>
        <xsl:value-of select="$param"/>
    </xsl:template>

Modes in XSLT allow us to invoke templates based on matching XPath selectors, which is a form of delegation:

    <xsl:template match="/">
        <!-- Apply templateA -->
        <xsl:apply-templates mode="templateA"/>
    </xsl:template>

    <xsl:template match="someElement" mode="templateA">
        <!-- Your templateA logic here -->
    </xsl:template>

The `for-each` loop control of XSLT uses the `position()` method to capture the index, and the current()` method to capture its value.
Enumerate these items:

    <items>
        <item>Apple</item>
        <item>Banana</item>
        <item>Cherry</item>
    </items>

Using a template:

    <xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform" version="1.0">
        <xsl:template match="/">
            <enumerated-items>
                <xsl:for-each select="items/item">
                    <enumerated-item>
                        <xsl:number value="position()" />
                        <xsl:value-of select="current()" />
                    </enumerated-item>
                </xsl:for-each>
            </enumerated-items>
        </xsl:template>
    </xsl:stylesheet>

XSLT will transform it to:

    <enumerated-items>
        <enumerated-item>1 Apple</enumerated-item>
        <enumerated-item>2 Banana</enumerated-item>
        <enumerated-item>3 Cherry</enumerated-item>
    </enumerated-items>

And now the data is annotated with the index and you can see the total count at a glance.

## UIML
 
UIML is an abstraction which can be used to generate XSLT, JSX, or any other tag based language easily using XSLT. Here is 'Hello World':

    <uiml>
      <part class="HelloWorld">
        <content>
          <data>
            <![CDATA[Hello, World!]]>
          </data>
        </content>
      </part>
    </uiml>


## XSLT Processor Interop
* https://stackoverflow.com/questions/1575111/can-an-xslt-insert-the-current-date

## RFC 6570
* https://docs.rs/uritemplate/0.1.2/uritemplate/
* https://www.javadoc.io/doc/com.damnhandy/handy-uri-templates/latest/com/damnhandy/uri/template/UriTemplate.html
* https://medialize.github.io/URI.js/uri-template.html
* https://godoc.org/google.golang.org/api/internal/third_party/uritemplates#example-Expand

## Transclusion

### MediaWiki
* https://en.wikipedia.org/wiki/Template:Short_URL
* https://en.wikipedia.org/wiki/Help:Transclusion
* https://www.mediawiki.org/wiki/Transclusion

Slots in web components vs XSLT transclusion
### Slots in Web Components

     <my-component>
       <p slot="mySlot">Content to be transcluded</p>
     </my-component>

     <script>
       this.shadowRoot.addEventListener('slotchange', (event) => {
         const slotContent = event.target.assignedNodes();
         // Handle the slot content as needed
       });
    </script>

### XSLT

     <!-- doc1.xml -->
     <chapter>
       <title>doc1.xml</title>
       <p>First paragraph</p>
       <transclusion src="doc2.xml"/>
       <p>Last paragraph</p>
     </chapter>

     <!-- XSLT stylesheet -->
     <xsl:template match="transclusion">
       <xsl:copy-of select="document(@src)"/>
     </xsl:template>


### MediaWiki

* https://en.wikipedia.org/wiki/Template:Citation_Style_documentation/url
* https://en.wikipedia.org/wiki/Category:Documentation_assistance_templates
* https://www.mediawiki.org/wiki/Help:TemplateData

### Declarative Markup

    <h2 id="page-one">foo</h2>
    <!-- content block -->
    <h2 class="footer">bar</h2>
    <h2 id="page-two" class="page-break">baz</h2>
    <!-- content block -->
    <h2 class="footer">bop</h2>
    <h2 id="page-three" class="page-break">buzz</h2>
    <!-- content block -->
    <h2 class="footer">blip</h2>
    <h2 id="page-four" class="page-break">bloop</h2>
    <!-- content block -->
    <h2 class="footer">blarg</h2>
    <h2 id="page-five" class="page-break">blech</h2>


    @media print {
        #page1, #page2, #page3, #page4, #page5 {
            page-break-after: always;
        }
        #page5 {
            page-break-after: auto; /* No page break after the last page */
        }
    }

### Semantic Markup
```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Social Network Timeline</title>
    <link
      href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css"
      rel="stylesheet"
    />
  </head>
  <body class="bg-gray-100 p-6">
    <div class="max-w-4xl mx-auto">
      <h1 class="text-3xl font-bold mb-6">
        Timeline of Social Network Domain Launches
      </h1>
      <div class="space-y-4">
        <div class="flex items-center">
          <span class="w-40">Friendster (2002)</span>
          <meter
            value="2002"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">LinkedIn (2003)</span>
          <meter
            value="2003"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">MySpace (2003)</span>
          <meter
            value="2003"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">Facebook (2004)</span>
          <meter
            value="2004"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">Twitter (2006)</span>
          <meter
            value="2006"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">Instagram (2010)</span>
          <meter
            value="2010"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">Pinterest (2010)</span>
          <meter
            value="2010"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">Snapchat (2011)</span>
          <meter
            value="2011"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
        <div class="flex items-center">
          <span class="w-40">TikTok (2016)</span>
          <meter
            value="2016"
            min="2000"
            max="2022"
            class="w-full h-6 bg-gray-200 border-2 border-gray-300 rounded"
          ></meter>
        </div>
      </div>
    </div>
  </body>
</html>
```

### Comparison
```
templating_engines:
  - name: "Jinja"
    primary_use: "Templating engine for Python"
    language: "Python"
    syntax: "{% %} for control flow, {{ }} for variables"
    customization: "Highly customizable with extensions"
    performance: "Fast rendering"
    learning_curve: "Moderate, especially for Python devs"
    community_support: "Active community"
    use_cases: "Web applications, data visualization"
  
  - name: "Django Template Language (DTL)"
    primary_use: "Templating engine for Django"
    language: "Python"
    syntax: "{% %} for control flow, {{ }} for variables"
    customization: "Built-in tags and filters"
    performance: "Moderate rendering"
    learning_curve: "Moderate, especially for Django devs"
    community_support: "Large community"
    use_cases: "Web applications"
  
  - name: "Server Side Includes (SSI)"
    primary_use: "Adding dynamic content to HTML pages"
    language: "HTML"
    syntax: "<!--# --> for directives"
    customization: "Limited to basic directives"
    performance: "Fast for small dynamic content"
    learning_curve: "Easy for HTML developers"
    community_support: "Limited community"
    use_cases: "Static websites with dynamic content"
  
  - name: "XSLT"
    primary_use: "Transforming XML documents"
    language: "XSL (a subset of XML)"
    syntax: "<xsl: > for control flow"
    customization: "Extensive transformation capabilities"
    performance: "Can be slow for large documents"
    learning_curve: "Steep, requires understanding of XML"
    community_support: "Active community"
    use_cases: "Data transformation, XML processing"
```
## References

* [JSP JSTL - OWASP](https://www.owasp.org/index.php/JSP_JSTL)

* [Using the HTML Template Element](https://www.blustemy.io/using-the-html-template-element/)

* [Why Haven’t We Stamped Out SQL Injection and XSS Yet? (pdf)](https://www.rsaconference.com/writable/presentations/file_upload/asec-f42.pdf)

* [Common Attacks on JSP Pages | Securing Servlets and JSPs in Sun Java System Application Server, Part 2 | InformIT](http://www.informit.com/articles/article.aspx?p=1334089&seqNum=4)

* [Refactoring JSP Scriptlets using JSTL and MVC Architecture | LinkedIn](https://www.linkedin.com/pulse/refactoring-jsp-scriptlets-using-jstl-mvc-amir-boroumand/)

* [10 Reasons to replace your JSPs with Freemarker Templates](https://blog.stackhunter.com/2014/01/17/10-reasons-to-replace-your-jsps-with-freemarker-templates/)

* [The Good and Bad parts of JSX – Roman Liutikov – Medium](https://medium.com/@roman01la/the-good-and-bad-parts-of-jsx-33d01ea5c21f)

* [XSS via a spoofed React element](http://danlec.com/blog/xss-via-a-spoofed-react-element)

* [Stealing Session Tokens on Plunker with an Angular Expression Injection](https://ryhanson.com/stealing-session-tokens-on-plunker-with-an-angular-expression-injection/)

* [Walkthrough for Angular Expression Injection Challenge](https://ryhanson.com/angular-expression-injection-walkthrough/)

* [How can I securely use CSS-in-JS with React?](https://reactarmory.com/answers/how-can-i-use-css-in-js-securely)

* [React Issue #1545: Escaping curly brackets](https://github.com/facebook/react/issues/1545)

* [A closer look at Underscore templates](http://2ality.com/2012/06/underscore-templates.html)

* [underscore.js | vAnnotate annotations](http://www.vannotate.com/examples/underscore.html)

* [How to use EJS Templating in a Node.js Application – freeCodeCamp](https://medium.freecodecamp.org/how-to-use-ejs-templating-in-a-node-js-application-ea9347a96c65)

* [Markdown – Harp, the static web server with built-in preprocessing](http://harpjs.com/docs/development/markdown)

* [Can I use a FreeMarker template with AngularJS? - Quora](https://www.quora.com/Can-I-use-a-FreeMarker-template-with-AngularJS)

* [reactjs - How to use sideNav of materialize css with react? - Stack Overflow](https://stackoverflow.com/questions/48911593/how-to-use-sidenav-of-materialize-css-with-react?rq=1)

* [Toby's Brain Dump ...: Sitemesh, my favourite web development companion](http://tmjee.blogspot.com/2012/11/sitemesh-my-favourite-web-development.html)

* [Introduction to SiteMesh Blog | Oracle Community](https://community.oracle.com/docs/DOC-983328)

* [Captain Debug's Blog: Adding Sitemesh to your Spring webapp](http://www.captaindebug.com/2011/09/adding-sitemesh-to-your-spring-webapp.html)

* [9.14. Using FreeMarker in a Web Application - Jakarta Commons Cookbook [Book]](https://www.safaribooksonline.com/library/view/jakarta-commons-cookbook/059600706X/ch09s15.html)

* [The htp and htf Packages](https://docs.oracle.com/cd/B14099_19/web.1012/b15896/pshtp.htm)

* [HTP](https://docs.oracle.com/cd/B28359_01/appdev.111/b28419/w_htp.htm#BABGJJIH)

* [MessageFormat (icu4j)](http://icu-project.org/applets/icu4j/4.1/docs-4_1_3/com/ibm/icu/text/MessageFormat.html)

* [CF2016: What's deprecated and/or 'no longer supported' (note: nothing 'removed') - Charlie Arehart's ColdFusion Troubleshooting Blog](http://www.carehart.org/blog/client/index.cfm/2016/2/22/cf2016_deprecated_features)

* [When Using ColdFusion No Longer Makes Sense | Blog](http://forta.com/blog/index.cfm/2012/11/25/When-Using-ColdFusion-No-Longer-Makes-Sense)

* [Stog : Start using Stog in 5 minutes](https://www.good-eris.net/stog/5-minutes.html)

* [MkDocs](https://www.mkdocs.org/)

* [Docusaurus · Easy to Maintain Open Source Documentation Websites](https://docusaurus.io/)

* [ES6 in Depth: Template Strings](https://hacks.mozilla.org/2015/05/es6-in-depth-template-strings-2/]

* [ObservableHQ: Introduction to HTML](https://observablehq.com/@observablehq/introduction-to-html)

* [Dreamweaver Template (DWT) Syntax](https://helpx.adobe.com/dreamweaver/using/template-syntax.html)

* [React JSX via ECMAScript 6 template strings](https://2ality.com/2014/07/jsx-template-strings.html)

* [Stack your classes within template literals](https://medium.com/@chrisnager/stack-your-classes-within-template-literals-d537bf463d4a)

* [MDN: String.raw](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/raw)

* [Announcing XHP-JS: Building efficient user interface components with Hack, React, and XHP](https://engineering.fb.com/open-source/announcing-xhp-js-building-efficient-user-interface-components-with-hack-react-and-xhp/)

* [Replacing JSX with Template Literals](https://medium.com/@anywhichway/replacing-jsx-with-template-literals-413c8ff3e588)

* [ES6 Tagged Template Literals](https://codeburst.io/javascript-es6-tagged-template-literals-a45c26e54761)

* [HyperScript Tagged Markup](https://news.ycombinator.com/item?id=18510922)

* [Jinja2 Changelog](https://jinja.palletsprojects.com/en/2.11.x/changelog/)

## Property Accessors
* https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors
* https://ocramius.github.io/blog/intercepting-public-property-access-in-php/
* https://wiki.php.net/rfc/write_once_properties


## XBL
* https://www.w3.org/TR/2012/NOTE-xbl-20120524/
* https://www.w3.org/TR/xbl-primer/
* https://www.w3.org/2008/webapps/wiki/XBL
* https://www.w3.org/TR/2001/NOTE-xbl-20010223/
* https://lists.w3.org/Archives/Public/public-appformats/2006Feb/att-0000/XBL-UCs-and-Reqs-2006-02-10-DRAFT.html
* https://wiki.whatwg.org/wiki/Component_Model_Use_Cases

## CSS
* https://www.linkedin.com/pulse/drawing-architecture-streetscapes-print-web-michael-weldon

## XProc
* https://github.com/xproc/3.0-specification

## YAML
* https://github.com/wwkimball/yamlpath

## JSON
* https://github.com/json-logic/json-logic-engine

## Liquid
* https://github.com/Shopify/liquid

## Jinja
* https://github.com/pallets/jinja

## minijinja
* https://lucumr.pocoo.org/2026/1/14/minijinja-go-port/

## Static Site Generators

### PHP
* [Sculpin](https://sculpin.io/)

### Python
* [Pelican](https://getpelican.com/)

### Ruby
* [Middleman](https://middlemanapp.com/)

### Perl
* [Dancer](http://perldancer.org/)

### Golang
* [Hugo](https://gohugo.io/)

### Node.js
* [Hexo](https://hexo.io/)

### OCaml
* [Soupault](https://github.com/PataphysicalSociety/soupault)

### Erlang
* [LambdaPad](https://github.com/gar1t/lambdapad)

## Wordpress Gutenberg
### Editing the Block Editor via Source Code

Editing the block editor via source code involves working with the **Gutenberg project** on GitHub. Here's a high-level overview of how you can do this:

## Portable Templating

* Data URIs - URI Templates allow for parameterization. This can be used to generate Data URIs with different embedded data based on the provided parameters
* XSLT - normalized processing instructions can be parameterized to create dynamic strings in XSLT
 
1. **Clone the Gutenberg Repository**: You can start by cloning the Gutenberg repository from GitHub. This will give you access to the entire codebase.
2. **Set Up Your Development Environment**: Make sure you have Node.js, npm, and a code editor like Visual Studio Code installed.
3. **Install Dependencies**: Navigate to the cloned repository and run `npm install` to install all the necessary dependencies.
4. **Create Custom Blocks**: You can create custom blocks by adding new JavaScript files in the `packages/blocks` directory. Each block should have an `edit` function that defines how the block is rendered and a `save` function that defines how the block's content is saved.
5. **Register Blocks**: Use the `registerBlockType` function to register your custom blocks with WordPress.
6. **Test Your Blocks**: You can test your custom blocks by running a local WordPress instance and adding the blocks to posts and pages.

For a more detailed guide, you can refer to the [Block Editor Handbook](https://developer.wordpress.org/block-editor/how-to-guides/platform/custom-block-editor/) on the WordPress Developer site.