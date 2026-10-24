## Pipeline
| Pipeline Stage            | Description                                                                 | BrightScript / SceneGraph Notes                          |
|---------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------|
| Text Node Initialization  | Create `Label` or `TextField` nodes to hold ASCII characters               | Use monospaced fonts for alignment (e.g., Courier)        |
| Font Selection            | Load a fixed-width font via `roFontRegistry` or `font` field in XML         | Ensure font supports ASCII glyphs cleanly                 |
| Layout Grid               | Arrange characters in a grid-like structure using `Group` or `LayoutGroup` | Manual positioning or use `RowList` for vertical stacks   |
| Character Injection       | Populate each node with ASCII strings or symbols                           | Use `text` field bindings or BrightScript logic           |
| Refresh Trigger           | Update nodes on input or timer events                                      | Use `observeField` or `m.top.setField()` for updates      |
| Rendering Pass            | SceneGraph rasterizes text nodes in Z-order                                | ASCII art appears as layered text, not pixel graphics     |
| Optimization              | Minimize node count; reuse `Label` nodes for dynamic ASCII frames          | Avoid deep nesting; cache static ASCII blocks             |

## Specifications
* https://developer.roku.com/docs/specs/direct-publisher-feed-specs/feed-spec.md
* https://developer.roku.com/docs/developer-program/dev-tools/brs-profiler-file-format.md

## Github 
* https://github.com/rokucommunity/brighterscript/blob/master/README.md
* https://github.com/lvcabral/brs-emu
* https://github.com/trending/brightscript
* https://github.com/search?q=org%3Abrightsign+brightscript&unscoped_q=brightscript

## Roku Devtools
* https://devtools.web.roku.com/
* https://developer.roku.com/docs/developer-program/dev-tools/ide-support.md
* https://developer.roku.com/docs/developer-program/publishing/packaging-channels.md
* https://blog.roku.com/developer/debug-protocol

## Telnet
* https://developer.roku.com/dev/docs/developer-setup
* https://developer.roku.com/docs/developer-program/debugging/debugging-channels.md

## NPM
* https://www.npmjs.com/package/eslint-plugin-roku

## Blogs
* https://willowtreeapps.com/ideas/announcing-new-build-tools-for-roku-and-brightscript
* https://blog.roku.com/developer
* http://www.weareratio.com/blog/roku_sdk_2/
* https://www.rokuguide.com/channels/games

## Tutorials
* https://developers.video.ibm.com/player-sdk/roku/latest/
* https://developers.cleeng.com/roku-introduction/
* https://marketing.adobe.com/resources/help/en_US/sc/appmeasurement/hbvideo/c_vhl_titlepage-roku.html

## Forums
* https://www.reddit.com/r/Roku/comments/6mld51/roku_os_losing_appeal_among_developers/

## Documents
* http://brightsignbiz.s3.amazonaws.com/documents/BrightScript%20Reference%20Manual%203.0.pdf
* https://www.slideshare.net/invalidname/introduction-to-the-roku-sdk
* https://developer.roku.com/dev/docs/sgnode-access

## Examples
* https://github.com/rokudev/samples/tree/master/ux%20components
* https://github.com/rokudev/RDP-feed

## Debugging 
* https://github.com/belltown/violetbug
* http://selil.com/archives/5367
* https://blog.roku.com/tips-to-improve-the-internet-and-wi-fi-connection-on-your-roku-player
* https://sdkdocs.roku.com/display/sdkdoc/Roku+Plugin+for+Eclipse+IDE
* https://blog.roku.com/developer/tutorial-roku-billing-services
* https://blog.roku.com/developer/tutorial-channel-packaging
* https://sdkdocs.roku.com/display/sdkdoc/Debugging+Your+Application
* https://www.reddit.com/r/Roku/comments/2usq8o/whats_up_with_the_open_ports_on_roku_3/
* https://blog.roku.com/developer/how-roku-channels-work
* https://blog.roku.com/developer/2016/03/03/scenegraph-tutorial