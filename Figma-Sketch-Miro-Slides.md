## Non-Vendor Lock-in Workdlow
```
+------------------+
|   Start with LLM |
+------------------+
          |
          v
+-----------------------------+
| Use ASCII prompts to        |
| generate SVG representation |
+-----------------------------+
          |
          v
+-----------------------------+
| Copy/Paste SVG into         |
| a text editor               |
+-----------------------------+
          |
          v
+-----------------------------+
| Save as .svg file           |
+-----------------------------+
          |
          v
+-----------------------------+
| Import SVG into draw.io     |
+-----------------------------+
          |
          v
+-----------------------------+
| Export diagram as PNG       |
+-----------------------------+
          |
          v
+-----------------------------+
| Import PNG into Miro        |
+-----------------------------+
```

## File Conversion
- **Miro**
  - Supported Formats:
    - `.SVG`
    - `.JSON` (via API)
    - `.RTB` (ZIP with JSON + assets)
  - Open Source Tools:
    - [Cloud Data Import CLI](https://github.com/miroapp/cloud-data-import)
    - [RTB unpacking guide](https://magicul.io/blog/how-to-import-rtb-files-in-miro-a-quick-step-by-step-guide)

- **Figma**
  - Supported Formats:
    - `.SVG`
    - `.PDF`, `.PNG`, `.JPG`, `.GIF` (raster formats only; limited editability)
  - Open Source Tools:
    - [Convertify](https://www.figma.com/community/import-export)
    - [html.to.design](https://www.figma.com/community/import-export)
    - [image.to.design](https://anything.to.design/blog/how-to-import-any-image-format-into-figma/)

- **Google Slides**
  - Supported Formats:
    - `.ODP` (OpenDocument Presentation)
    - `.MD` (via CLI tools)
  - Open Source Tools:
    - [`md2googleslides`](https://github.com/googleworkspace/md2googleslides)
    - [`deck`](https://github.com/topics/google-slides)
    - [`figma-to-google-slides`](https://github.com/topics/google-slides)

## Figma
### Dev Mode
* https://www.figma.com/developers/api#library-analytics-endpoints
* https://help.figma.com/hc/en-us/articles/27882809912471-Variables-in-Dev-Mode
* https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode
* https://www.figma.com/blog/everything-you-need-to-know-about-dev-mode/