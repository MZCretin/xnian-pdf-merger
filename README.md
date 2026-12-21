# PDF Merger

Merge PDF files locally in your browser, reorder the input documents, and download one combined PDF.

**[Try the live online demo](https://xnian.app/files/merge-pdf/?utm_source=github&utm_medium=referral&utm_campaign=merge_pdf)**

Built by [XNian Studio](https://xnian.app/). Try the hosted tool immediately or download the source to run it yourself.

## Features

- Combine two or more PDFs without uploading documents.
- Reorder and remove documents before merging.
- Preserve page order within each input document.
- Download a combined PDF using bundled pdf-lib.

## Run locally

Download this repository as a ZIP, extract it, and open `index.html` in a current browser. Keep `app.js` and `styles.css` beside it. The complete application runs without a build step or CDN.

For a stable browser origin, serve the directory with Python 3.

```sh
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/). The same three application files can be hosted on any static web server.

## Source files

- `index.html` contains the English interface and accessible controls.
- `app.js` contains the readable browser logic, utility functions, and bundled dependencies.
- `styles.css` contains the responsive layout and tool styling.
- `LICENSE` covers the application under MIT.
- `THIRD_PARTY_NOTICES.md` contains the licenses for every bundled package.

## Privacy

All processing runs in your browser. This standalone application includes no analytics, remote scripts, or file-upload endpoint. Files, subtitle contents, keyboard events, and test results remain on your device. Clicking the demo link visits xnian.app with GitHub referral parameters. The hosted site has its own privacy behavior.

## Browser support and limitations

Use a current Chrome, Edge, Firefox, or Safari browser. Up to 30 input files and 120 MiB total. Encrypted or malformed PDFs are rejected. Bookmarks, signatures, and interactive forms may not survive page copying. Large documents can exceed browser memory.

## How to use this tool

1. **Get started.** Select PDF files, arrange them with the move buttons, then download the combined PDF.

## Frequently asked questions

### Are PDF bookmarks preserved?

The output keeps the requested pages. Document bookmarks are omitted.

## License

MIT © 2026 MZCretin. See [LICENSE](LICENSE). Bundled dependencies retain their licenses in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
