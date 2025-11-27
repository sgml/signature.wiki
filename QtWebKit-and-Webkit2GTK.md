## Environment Variables
### GNOME Web / WebKitGTK Environment Variables

- WEBKIT_DISABLE_DMABUF_RENDERER  
  Disables the DMA-BUF renderer path (GPU accelerated rendering). Forces software rendering.

- WEBKIT_DISABLE_COMPOSITING_MODE  
  Turns off accelerated compositing. Useful if GPU drivers cause glitches.

- WEBKIT_DISABLE_ACCELERATED_2D_CANVAS  
  Disables GPU acceleration for `<canvas>` rendering. Falls back to CPU.

- WEBKIT_DISABLE_WEBGL  
  Disables WebGL entirely. Prevents GPU usage for 3D contexts.

- WEBKIT_DISABLE_JIT  
  Disables the JavaScript JIT compiler. Slower, but sometimes needed for debugging or security.

- WEBKIT_FORCE_SANDBOX  
  Forces WebKitGTK to run with its sandbox enabled, even if disabled by default.

- WEBKIT_DISABLE_SANDBOX  
  Disables the WebKitGTK sandbox (not recommended for security reasons).

- WEBKIT_DISABLE_X11_ACCELERATION  
  Disables X11 hardware acceleration paths (useful if running under X11 with buggy drivers).

- WEBKIT_DISABLE_WAYLAND_ACCELERATION  
  Disables Wayland hardware acceleration paths.

- WEBKIT_DISABLE_VIDEO_ACCELERATION  
  Disables VA-API video decoding acceleration.

## Implementations
```
[[browser]]
name = "GNOME Web (Epiphany)"
package = "epiphany (WebKitGTK)"
engine = "WebKitGTK / WebKit2"
status = "active"
github = "https://github.com/GNOME/epiphany"
linux_mint_compat = "high"
notes = "GNOME‑integrated browser; primary WebKit implementation on Linux"

[[browser]]
name = "surf (suckless)"
package = "surf (WebKit2GTK)"
engine = "WebKit2GTK"
status = "active"
github = "https://github.com/mrdotx/surf"
linux_mint_compat = "medium"
notes = "Minimal wrapper around WebKit2GTK"

[[browser]]
name = "Midori"
package = "midori (community packages)"
engine = "WebKitGTK"
status = "active"
github = "https://github.com/goastian/midori-desktop"
linux_mint_compat = "medium"
notes = "Lightweight browser; multiple maintained forks"

# QtWebKit-compatible / Qt-focused projects (active; QtWebKit support is legacy, optional, or conditional)
[[browser]]
name = "Otter Browser"
package = "otter-browser"
engine = "Qt (QtWebEngine primary; optional/legacy QtWebKit support in some builds)"
status = "active"
github = "https://github.com/OtterBrowser/otter-browser"
linux_mint_compat = "medium"
notes = "Project aims to recreate classic Opera UI; historically supported QtWebKit and can be built with legacy QtWebKit on some platforms"

[[browser]]
name = "Falkon"
package = "falkon (Qt-based)"
engine = "QtWebEngine (originated from QtWebKit/QupZilla lineage); legacy QtWebKit support historically"
status = "active"
github = "https://github.com/KDE/falkon"
linux_mint_compat = "high"
notes = "Continuation of QupZilla; currently uses QtWebEngine but traces to QtWebKit era; recommended on Mint as a Qt browser option"
```

## Migration from MFC
### HexoSys
  - Migrated legacy MFC application to Qt C++
  - Used Qt Designer and QtWinMigrate for UI modernization
  - [MFC Migration Case Study](https://www.hexosys.com/blog/integrating-qt-into-mfc-based-project-hexosys-case-study.html)
  - [Qt Training Course](https://hexosys.com/courses/qt-for-modern-application-development.html)

### KDAB
  - Provides KDWinUtils: Qt-based API mimicking MFC classes
  - Offers consulting and tooling for MFC to Qt migration
  - [KDWinUtils MFC API Docs](https://docs.kdab.com/kdwinutils/latest/md_docs_2mfc-developers.html)
  - [KDAB Qt Tools Documentation](https://docs.kdab.com/)

### Qt Company (QtWinMigrate)
  - QtWinMigrate enables embedding Qt widgets in MFC apps
  - Supports gradual migration and hybrid UI strategies
  - [QtWinMigrate API Docs](https://docs.huihoo.com/qt/solutions/4/qtwinmigrate/)

## Webkit GTK
* https://trac.webkit.org/wiki/WebKit2
* https://trac.webkit.org/wiki/SecurityIssuesinWebKit2016
* https://trac.webkit.org/wiki/Acronyms
* https://trac.webkit.org/wiki/Applications%20using%20WebKit
* https://trac.webkit.org/wiki/ApplicationsGtk
* https://trac.webkit.org/wiki/QtWebKitTableOfFeatures20

## WebkitJavaScriptBridge
* https://swiftpackageindex.com/Lision/WKWebViewJavascriptBridge
* https://www.npmjs.com/package/webview-javascript-bridge
* https://cocoapods.org/pods/WebViewJavascriptBridge