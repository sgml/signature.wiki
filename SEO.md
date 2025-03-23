# minimalist
```
seo_strategies:
  - ensure_js_rendering:
      description: Ensure search engine crawlers can render JavaScript.
      steps:
        - Allow crawlers access via <meta name="robots" content="index, follow">.
        - Avoid dynamic user-agent-based rendering (no cloaking).
  - expose_core_content_early:
      description: Structure JavaScript to load and display key content early.
      steps:
        - Avoid delaying critical content via late API calls or unnecessary deferrals.
  - use_descriptive_html:
      description: Use descriptive and semantic HTML tags.
      examples:
        - title_tag: "<title>Page Title</title>"
        - meta_tag: "<meta name='description' content='Description here'>"
        - headers: "<h1>, <h2>, <h3> for content hierarchy"
  - optimize_urls:
      description: Leverage clean URLs using pushState for better crawlability.
      example: "history.pushState({}, 'Page Title', '/new-page-url');"
  - enable_deep_links:
      description: Ensure dynamic pages are accessible via unique URLs.
      avoid: Hash-based navigation (e.g., /#page1).
  - balance_lazy_loading:
      description: Lazy load non-critical resources but ensure above-the-fold content is rendered early.
  - avoid_event_delays:
      description: Ensure essential content is not hidden behind delayed events or timers.
      steps:
        - Render critical content within 5 seconds for proper indexing.
  - use_google_search_console:
      description: Test and monitor indexing using Google Search Console.
      steps:
        - Use the URL Inspection Tool to confirm visibility of rendered content.
  - avoid_fragments:
      description: Avoid using hash-based URLs (e.g., #) for unique pages.
      recommendation: Use clean URLs like /example/content.
  - optimize_js_delivery:
      description: Minify and defer non-critical JavaScript for faster load times.
```

# markup

    <title>
        AWK on CSV
    </title>
    <meta name="keywords" content="awk_csv"/>
    <link rel="contents" href="awk_csv" title="Sitemap"/>
    <link rel="alternate" type="text/html" title="Plain HTML" href="/awk_csv"/>
    <link rel="canonical" href="/awk_csv"/>
    <input type="hidden" name="id" value="awk_csv" />
    <a href="/awk_csv" class="breadcrumbs" title="awk_csv">AWK CSV</a>
    <img src="awk_csv.png" width="2" height="1" alt="awk_csv" />
    <script type="text/javascript">/*<![CDATA[*/var ____awk_csv = {"id":"awk_csv"};/*!]]>*/</script>
    <bdi>awk_csv</bdi>

## inbound links
* pinterest
* reddit
* tumblr
* fandom