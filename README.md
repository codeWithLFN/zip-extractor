# ZIP Extractor

A browser-based ZIP archive explorer built with Next.js, React, TypeScript and JSZip. File contents are processed in the browser by the current implementation; no upload endpoint is present in this repo.

## Features

- Drag and drop or choose a ZIP file, browse folders, search and filter file types.
- Preview supported text, images and PDFs.
- Download individual files, folders or a selection as a ZIP.
- Open nested archives and recursively extract nested ZIPs into a new archive.

## Development

```bash
npm install
npm run dev
```

Open the local URL printed by Next.js. For a production build:

```bash
npm run build
npm start
```

## Browser limits

The current implementation limits input ZIP size to 300 MB and checks file count, preview size, uncompressed size and nested depth. These are protective limits, not a guarantee against every malformed archive; avoid untrusted archives and expect large files to consume device memory.

## Layout

- `app/page.tsx` — archive explorer, previews and extraction.
- `app/layout.tsx` — root layout and metadata.
- `package.json` — dependencies and commands.
